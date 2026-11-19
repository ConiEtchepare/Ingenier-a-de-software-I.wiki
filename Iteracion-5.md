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

## Paso 6: Dibujo de Vistas y Documentación de Decisiones de Diseño

### Vista de Módulos 

```mermaid
flowchart TD
    Sistema["Sistema Trotamundos"]
    
    Sistema --> Gateway["Módulo API Gateway"]
    Sistema --> SvcBot["Módulo Servicio de Asistente Virtual (Nuevo)"]
    Sistema --> SvcCore["Módulo Servicio Central de Itinerarios"]
    Sistema --> ModPers["Módulo de Persistencia y Caché"]

    SvcBot -. "Depende de interfaz" .-> SvcCore
    SvcBot -. "Almacena sesión en" .-> ModPers

    classDef root fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef nuevo fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef exist fill:#e2e8f0,stroke:#64748b,color:#0f172a;

    class Sistema root;
    class SvcBot nuevo;
    class Gateway,SvcCore,ModPers exist;
```

#### Leyenda – Vista de Módulos:
- Caja oscura: Sistema global Trotamundos.
- Caja amarilla: Nuevo módulo incorporado en la segunda entrega (Servicio de Asistente Virtual).
- Cajas grises: Módulos existentes definidos en iteraciones previas.
- Flecha: Composición estructural (es parte de).
- Flecha punteada: Dependencia funcional restringida mediante contratos internos.

### Vista de Componentes y Conectores

```mermaid
flowchart TD
    Cliente["Cliente Web / Móvil"]
    Gateway["API Gateway"]
    SvcBot["Servicio de Asistente Virtual<br/>(Instancias Stateless Replicadas)"]
    Cache[("Caché en Memoria<br/>(Sesiones Chat + Itinerarios)")]
    SvcCore["Servicio Central de Itinerarios"]
    Enrutador["Enrutador de Agencias"]

    Cliente <-->|"1. POST /assistant/messages (HTTPS)"| Gateway
    Gateway <-->|"2. Enruta + JWT (HTTP/gRPC)"| SvcBot
    SvcBot <-->|"3. Lee/Actualiza sesión (< 5 ms)"| Cache
    SvcBot <-->|"4a. Consulta estado / ajuste menor"| SvcCore
    SvcBot -- "4b. Deriva caso complejo" --> Enrutador

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef gw fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef bot fill:#dcfce7,stroke:#16a34a,color:#14532d,font-weight:bold;
    classDef db fill:#f1f5f9,stroke:#475569,color:#0f172a;

    class Cliente client;
    class Gateway gw;
    class SvcBot bot;
    class Cache,SvcCore,Enrutador db;
```

#### Leyenda – Vista de Componentes y Conectores:
- Componente azul: Aplicaciones cliente (Web y Móvil).
- Componente amarillo (API Gateway): Punto único de entrada con autenticación y rate limiting.
- Componente verde (Servicio de Asistente Virtual): Microservicio stateless replicable horizontalmente.
- Componentes grises: Infraestructura compartida de caché y servicios de dominio reutilizados.
- Flecha: Comunicación sincrónica petición-respuesta / delegación.

### Registro de Decisiones de Diseño
- [ADR-10](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-10): Despliegue como Microservicio Stateless Independiente con Comunicación REST vía API Gateway.
- [ADR-11](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-11): Gestión Efímera de Contexto Conversacional en Caché Distribuida con TTL.

## Paso 7: Evaluación de Diseño

### Análisis Cuantitativo contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Tácticas Aplicadas | Estimación Cuantitativa y Justificación | Trade-offs y Riesgos Pendientes |
| :--- | :--- | :--- | :--- | :--- |
| **QA-03** *(Escalabilidad en Picos Climáticos)* | **Conseguido** | *Stateless Service*, *Increase Resources* | Al no retener estado en RAM local, el servicio escala horizontalmente de $N$ a $N+K$ réplicas en segundos ante ráfagas masivas (`2M WAU`), manteniendo **0% de impacto** en CPU/I/O sobre el *Servicio Central* y su base OLTP. | Requiere dimensionar la memoria de la caché distribuida para absorber sesiones concurrentes en picos (estimando $\approx 4\text{ KB}$ por sesión activa, $100.000$ chats simultáneos consumen solo $\approx 400\text{ MB}$ de RAM). |
| **QA-01** *(Latencia de Respuesta <=800 ms)* | **Parcialmente conseguido** | *Maintain Multiple Copies of Data*, *Use an Intermediary* | La sobrecarga de infraestructura del nuevo servicio suma: Gateway ($\le 15\text{ ms}$) + lectura/escritura de sesión en caché ($\le 8\text{ ms}$) + lectura de itinerario cacheado ($\le 10\text{ ms}$) = **$\approx 33\text{ ms}$**, dejando $> 760\text{ ms}$ libres dentro del presupuesto de $800\text{ ms}$. Queda pendiente acotar el tiempo de clasificación interna de intenciones en la Iteración 6. | Depende de la latencia del motor NLU/LLM que se instancie internamente en la siguiente iteración. |
| **RF-08** *(Asistente Virtual de Primer Nivel)* | **Parcialmente conseguido** | *Restrict Dependencies* | Queda definida la interfaz externa (`POST /assistant/messages`) y la conexión hacia los servicios de dominio, pero falta descomponer la lógica interna de clasificación de intenciones y decisión de escalamiento a agencias. | Se completa el refinamiento interno en la Iteración 6. |

### Revisión del Objetivo y Decisión de Continuidad

| Dimensión | Evaluación |
| :--- | :--- |
| **Logro del objetivo de la iteración** | **Conseguido.** El *Servicio de Asistente Virtual* quedó integrado de forma aislada, *stateless* y trazable mediante contrato OpenAPI. |
| **Evaluación del propósito de diseño** | **Arquitectura en progreso.** La topología externa y el manejo de sesiones están resueltos, pero el interior del asistente sigue siendo una caja negra respecto a cómo interpreta mensajes y decide cuándo derivar a una agencia. |
| **Decisión de continuidad** | **Continuar iterando.** Se realizará un refinamiento interno (Nivel 2) sobre el *Servicio de Asistente Virtual* para resolver la clasificación de intenciones (`QA-06`) y las reglas de escalamiento hacia el *Enrutador de Agencias* (`RF-08`, `RF-06`). |