# Iteración 5: Integración y Escalabilidad del Asistente Virtual

En esta quinta iteración, se incorpora el **Servicio de Asistente Virtual (Opción B)** a la arquitectura distribuida de Trotamundos. El objetivo es definir su frontera como microservicio independiente, su canal de comunicación con los clientes y su estrategia de gestión de estado conversacional para soportar ráfagas de tráfico durante disrupciones climáticas sin impactar la latencia ni la estabilidad del *Servicio Central de Itinerarios*.

## Paso 2: Establecimiento del Objetivo de la Iteración
* **Objetivo de la iteración:** Integrar el *Servicio de Asistente Virtual* detrás del *API Gateway* como un servicio *stateless* horizontalmente escalable, definiendo su protocolo de comunicación con clientes y el almacenamiento temporal del contexto de sesión.
* **Impulsores seleccionados:**
  * **RF-08:** Habilitar el punto de entrada conversacional conectado al ecosistema de itinerarios.
  * **QA-01 y QA-03:** Garantizar baja latencia y aislamiento frente a picos de soporte en disrupciones.

## Paso 3: Selección de los Elementos del Sistema a Refinar
De la arquitectura de Nivel 1 de Trotamundos, se incorpora y posiciona el siguiente elemento conectado al *API Gateway*, la *Caché en Memoria* y el *Servicio Central de Itinerarios*:
* **Servicio de Asistente Virtual (Chatbot).**

## Paso 4: Identificación y Selección de los Conceptos de Diseño

### Evaluación y Comparación de Alternativas Arquitectónicas

| Criterio / Driver | Alternativa 1: Módulo Embebido Stateful en Servicio Central | Alternativa 2: WebSockets Persistentes con Sesión en Memoria Local | Alternativa 3: Microservicio Stateless REST + Contexto de Sesión en Caché Distribuida |
| :--- | :--- | :--- | :--- |
| **Descripción** | Agregar los endpoints de chat dentro del *Servicio Central de Itinerarios* manteniendo las conversaciones en RAM local. | Desplegar un servicio de chat separado usando conexiones WebSocket permanentes y sesiones afines (*sticky sessions*). | Microservicio independiente *stateless* expuesto vía HTTPS/REST en el *API Gateway*, con historial de sesión almacenado en la *Caché en Memoria* (Redis). |
| **Escalabilidad (`QA-03`)** | **Crítica (Incumple):** Las ráfagas de soporte durante tormentas compiten por CPU/RAM con las consultas y escrituras de reservas. | **Media:** Las conexiones persistentes y las *sticky sessions* dificultan el autoescalado rápido y desbalancean nodos ante caídas. | **Óptima:** Cualquier réplica puede atender cualquier mensaje; autoescalado horizontal inmediato sin pérdida de contexto conversacional. |
| **Performance (`QA-01`)** | **Variable:** Se degrada cuando aumentan simultáneamente las lecturas de itinerarios y el tráfico de soporte. | **Baja latencia de transporte:** Evita *handshake* HTTP por mensaje, pero agrega complejidad de reconexión en redes móviles inestables. | **Óptima y predecible:** Peticiones REST cortas ($\le 15\text{ ms}$ Gateway + $\le 5\text{ ms}$ lectura de sesión en caché), cumpliendo el presupuesto $\le 800\text{ ms}$. |
| **Disponibilidad (`QA-02`)** | **Bajo:** Una caída o saturación del motor conversacional tumba el panel principal de viajes. | **Alto:** Aisla el chat, pero la pérdida de un nodo corta las sesiones activas en memoria local. | **Óptima:** Falla aislada; si una instancia del bot cae, el balanceador redirige el siguiente mensaje a otra réplica sin perder la sesión. |

### Tácticas de Atributos de Calidad Seleccionadas

* **Tácticas de Escalabilidad y Disponibilidad (QA-03, QA-02):**
  * *Increase Resources / Stateless Service:* Diseño del *Servicio de Asistente Virtual* sin estado interno en memoria local, permitiendo replicación horizontal elástica ante picos climáticos.
  * *Maintain Multiple Copies of Data:* Persistencia temporal del contexto conversacional (session_id, últimos mensajes e identificador de viaje activo) en la *Caché en Memoria* distribuida con TTL de 30 minutos.
* **Tácticas de Performance y Modificabilidad (QA-01, RF-08):**
  * *Use an Intermediary:* Exposición unificada del asistente a través del *API Gateway* (POST /api/v1/assistant/messages), reutilizando la autenticación JWT y el *Rate Limiting* ya definidos en la Iteración 1.
  * *Restrict Dependencies:* Prohibición de acceso directo a la Base de Datos Transaccional. El asistente consume únicamente interfaces de dominio del *Servicio Central* y del *Enrutador de Agencias*.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Microservicio Stateless REST + Contexto de Sesión en Caché Distribuida)**. Se descarta embeber el chat en el *Servicio Central* para proteger el núcleo transaccional en disrupciones, y se descartan WebSockets con sesiones locales por añadir complejidad de afinidad de nodos en clientes móviles. Las decisiones de esta iteración se registran en [ADR-10](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-10) y [ADR-11](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-11).

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades
* **Servicio de Asistente Virtual:** Microservicio *stateless* responsable de recibir turnos de conversación autenticados, recuperar y actualizar el estado de la sesión en caché y coordinar la resolución de primer nivel.
* **Almacén de Sesiones (Caché en Memoria):** Espacio de claves dedicado (chat:session:{sessionId}) que mantiene la ventana de contexto reciente de cada usuario con expiración automática.

### Definición de Interfaces y Contratos
* **Cliente Web/Móvil <-> API Gateway <-> Servicio de Asistente Virtual:** Contrato REST síncrono (POST /api/v1/assistant/messages, GET /api/v1/assistant/sessions/{sessionId}) especificado en api/openapi.yaml.
* **Servicio de Asistente Virtual <-> Caché en Memoria:** Protocolo binario TCP clave-valor para lectura/escritura atómica del historial de sesión (< 5 ms).
* **Servicio de Asistente Virtual <-> Servicios de Dominio:** Invocaciones internas hacia el *Servicio Central de Itinerarios* (Iteración 3) y el *Enrutador de Agencias* (Iteración 4).