# Iteración 6: Refinamiento Interno del Asistente Virtual – Intenciones y Escalamiento

En esta sexta y última iteración, el diseño hace un "zoom" interno sobre el **Servicio de Asistente Virtual** definido en la Iteración 5. El objetivo es estructurar sus submódulos internos para interpretar las intenciones del usuario sin acoplar el sistema a un proveedor de inteligencia artificial o motor de lenguaje específico (QA-06), resolver operaciones simples de consulta o reprogramación menor, y derivar automáticamente los casos complejos hacia el *Enrutador de Agencias* (RF-08 y RF-06).

## Paso 2: Establecimiento del Objetivo de la Iteración
* **Objetivo de la iteración:** Descomponer el *Servicio de Asistente Virtual* en submódulos cohesivos que separen la orquestación de diálogo, la clasificación de intenciones encapsulada y la política de escalamiento hacia agencias.
* **Impulsores seleccionados:**
  * **RF-08 y RF-06:** Resolución autónoma vs. derivación inteligente a agencias.
  * **QA-06 y QA-01:** Desacoplamiento del motor NLU/LLM y control de latencia interna.

## Paso 3: Selección de los Elementos del Sistema a Refinar
De la arquitectura definida en la Iteración 5, seleccionamos el componente conversacional para descomponerlo en Nivel 2:
* **Servicio de Asistente Virtual (Chatbot).**

## Paso 4: Identificación y Selección de los Conceptos de Diseño

### Evaluación y Comparación de Alternativas Arquitectónicas

| Criterio / Driver | Alternativa 1: Script Monolítico de Condicionales (`if/else`) | Alternativa 2: Agente LLM Autónomo con Acceso Directo a APIs | Alternativa 3: Orquestador de Flujo + Adaptador NLU Encapsulado + Gestor de Escalamiento por Umbral |
| :--- | :--- | :--- | :--- |
| **Descripción** | Evaluar palabras clave directamente en el controlador HTTP y ejecutar acciones dentro del mismo bloque de código. | Delegar todas las decisiones y llamadas a herramientas (*function calling*) directamente a un LLM externo sin reglas intermedias. | Separar un *Orquestador* determinístico, un *Adaptador NLU* encapsulado (estrategia híbrida reglas/modelo) y un *Gestor de Escalamiento* basado en complejidad y confianza. |
| **Evolucionabilidad (`QA-06`)** | **Crítica (Incumple):** Agregar nuevas intenciones o integrar un modelo NLU/LLM exige reescribir el controlador principal. | **Media:** Cambiar de proveedor de LLM altera el comportamiento de ejecución de acciones críticas. | **Óptima:** El *Adaptador NLU* expone una interfaz interna única (`Clasificar(texto, contexto)`); cambiar el motor subyacente tiene **0 impacto** en las acciones. |
| **Control y Seguridad de Escalamiento (`RF-08`, `RF-06`)** | **Rígido:** Falla ante phrasing ambiguo y no adjunta contexto estructurado al derivar. | **Riesgoso:** Puede alucinar reprogramaciones complejas o ejecutar cambios sin confirmación explícita del usuario. | **Óptima:** Las acciones están gobernadas por políticas determinísticas; si la confianza es baja ($< 0,75$) o el caso es complejo, escala de forma segura al *Enrutador de Agencias*. |
| **Latencia (`QA-01`)** | **Muy baja ($\approx 5\text{ ms}$):** Pero limitada a coincidencias exactas. | **Alta ($800\text{–}2500\text{ ms}$):** Penaliza consultas simples de estado por encima del umbral de $800\text{ ms}$. | **Óptima ($\le 50\text{ ms}$ en clasificación local):** Mantiene el tiempo total en **$\approx 85\text{–}150\text{ ms}$** ($\ll 800\text{ ms}$). |

### Tácticas de Atributos de Calidad Seleccionadas

* **Tácticas de Modificabilidad y Evolucionabilidad (QA-06):**
  * *Split Module:* División interna del *Servicio de Asistente Virtual* en tres responsabilidades claras: *Orquestador Conversacional*, *Adaptador NLU* y *Gestor de Escalamiento*.
  * *Encapsulate / Use an Intermediary:* Encapsulamiento del motor de clasificación de intenciones detrás de una interfaz estándar IntentClassifier, permitiendo intercambiar un clasificador ligero local por un LLM externo mediante configuración.
* **Tácticas de Interoperabilidad y Fiabilidad Funcional (RF-08, RF-06):**
  * *Abstract Common Services:* Reutilización directa de la interfaz DerivarItinerario(idViaje, idAgencia, resumenContexto) del *Enrutador de Agencias* para transferir casos complejos sin duplicar lógica de adaptadores externos.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Orquestador de Flujo + Adaptador NLU Encapsulado + Gestor de Escalamiento por Umbral)**, descartando el script monolítico por rigidez (QA-06) y el agente LLM sin restricciones por latencia (QA-01) y riesgo operativo en modificaciones de reservas. Las resoluciones de esta iteración se documentan en [ADR-12](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-12) y [ADR-13](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-13).

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades
* **Orquestador Conversacional:** Coordina el ciclo de vida de cada turno de conversación, recupera el contexto de sesión, invoca al *Adaptador NLU*, enruta la intención hacia el ejecutor correspondiente y formatea la respuesta estructurada (texto + acciones sugeridas).
* **Adaptador NLU (Clasificador de Intenciones):** Encapsula el análisis del mensaje del usuario y retorna una estructura normalizada con la intención detectada (CONSULTAR_ESTADO, REPROGRAMAR_MENOR, ESCALAR_AGENCIA, AYUDA_GENERAL), entidades extraídas (idViaje, codigoReserva, nuevaFecha) y puntaje de confianza (0.0 a 1.0).
* **Ejecutor de Consultas y Ajustes Menores:** Resuelve operaciones de primer nivel invocando al *Servicio Central de Itinerarios* (consulta de estado de vuelo/hotel en caché o solicitud de ajuste menor soportado).
* **Gestor de Escalamiento:** Evalúa si la intención corresponde a un problema complejo (cancelación múltiple, pérdida de conexión, reclamo comercial) o si el nivel de confianza NLU es inferior al umbral (< 0,75), disparando la derivación hacia el *Enrutador de Agencias* con el resumen de la conversación.

### Definición de Interfaces y Contratos
* **Orquestador <-> Adaptador NLU:** Interfaz interna Classify(mensaje string, historial []Mensaje) -> IntentResult (desacoplada de la implementación concreta del motor).
* **Ejecutor de Consultas <-> Servicio Central de Itinerarios:** Llamada interna GetItinerarySummary(idViaje) / RequestMinorUpdate(idViaje, cambio).
* **Gestor de Escalamiento <-> Enrutador de Agencias:** Llamada interna DerivarItinerario(idViaje, idAgencia, resumenChat) reutilizando el contrato definido en la Iteración 4.

---

## Paso 6: Dibujo de Vistas y Documentación de Decisiones de Diseño

### Vista de Módulos

```mermaid
flowchart TD
    SvcBot["Servicio de Asistente Virtual (Nivel 1)"]
    
    SvcBot --> ModOrq["Módulo Orquestador Conversacional"]
    SvcBot --> ModNLU["Módulo Adaptador NLU (Encapsulado)"]
    SvcBot --> ModExec["Módulo Ejecutor de Consultas y Ajustes"]
    SvcBot --> ModEsc["Módulo Gestor de Escalamiento"]

    classDef l1 fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef l2 fill:#e2e8f0,stroke:#64748b,color:#0f172a,font-weight:bold;

    class SvcBot l1;
    class ModOrq,ModNLU,ModExec,ModEsc l2;
```

#### Leyenda – Vista de Módulos:
- Caja oscura: Microservicio Servicio de Asistente Virtual definido en la Iteración 5.
- Cajas grises: Submódulos internos obtenidos mediante Split Module y Encapsulate.
- Flecha: Relación estructural es parte de (descomposición jerárquica).

### Vista de Componentes y Conectores

```mermaid
flowchart TD
    Gateway["API Gateway"]
    
    subgraph BotInterno ["Servicio de Asistente Virtual (Nivel 2)"]
        Orq["Orquestador Conversacional"]
        NLU["Adaptador NLU<br/>(Interface IntentClassifier)"]
        Exec["Ejecutor Primer Nivel"]
        Esc["Gestor de Escalamiento<br/>(Reglas + Umbral Confianza)"]
        
        Orq <-->|"1. Classify(texto, contexto)"| NLU
        Orq -- "2a. Intención simple (confianza ≥ 0,75)" --> Exec
        Orq -- "2b. Caso complejo / baja confianza" --> Esc
    end

    Cache[("Caché en Memoria<br/>(Sesiones)")]
    SvcCore["Servicio Central de Itinerarios"]
    Enrutador["Enrutador de Agencias<br/>(Iteración 4)"]

    Gateway <-->|"POST /assistant/messages"| Orq
    Orq <-->|"Lee/Guarda contexto"| Cache
    Exec <-->|"Consulta estado / ajuste menor"| SvcCore
    Esc -- "DerivarItinerario + Resumen" --> Enrutador

    classDef gw fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef comp fill:#f1f5f9,stroke:#475569,color:#0f172a;
    classDef nlu fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,font-weight:bold;
    classDef ext fill:#dcfce7,stroke:#16a34a,color:#14532d;

    class Gateway gw;
    class Orq,Exec,Esc comp;
    class NLU nlu;
    class Cache,SvcCore,Enrutador ext;
```

#### Leyenda – Vista de Componentes y Conectores:
- Componente amarillo (API Gateway): Punto de entrada de las peticiones de chat.
- Componente azul (Adaptador NLU): Componente encapsulado que abstrae el motor de procesamiento de lenguaje.
- Componentes grises: Submódulos internos de orquestación, ejecución de primer nivel y decisión de escalamiento.
- Componentes verdes: Servicios y almacenes externos al bot reutilizados mediante contratos internos.
- Flecha: Comunicación sincrónica interna y delegación hacia servicios de dominio.

### Registro de Decisiones de Diseño
- [ADR-12](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-12): Encapsulamiento del Motor de Procesamiento de Lenguaje mediante Adaptador NLU.
- [ADR-13](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-13): Política Híbrida de Escalamiento a Agencias Basada en Complejidad y Umbral de Confianza.

## Paso 7: Evaluación de Diseño

### Análisis Cuantitativo contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Tácticas Aplicadas | Estimación Cuantitativa y Justificación | Trade-offs y Riesgos Pendientes |
| :--- | :--- | :--- | :--- | :--- |
| **RF-08 y RF-06** *(Soporte Primer Nivel y Escalamiento a Agencia)* | **Conseguido** | *Split Module*, *Abstract Common Services* | Resuelve automáticamente las consultas de estado y ajustes menores; ante casos complejos o confianza NLU **$< 0,75$**, invoca en **$< 15\text{ ms}$** al *Enrutador de Agencias* adjuntando el historial resumido para evitar que el usuario repita su problema. | Requiere calibrar periódicamente las palabras clave/intenciones de escalamiento para minimizar derivaciones innecesarias. |
| **QA-06** *(Evolucionabilidad del Motor NLU/LLM)* | **Conseguido** | *Encapsulate* (*Adaptador NLU*) | Cambiar el motor subyacente (ej. pasar de un clasificador determinístico/local en el prototipo a un modelo LLM externo en producción) requiere **0 modificaciones** en el *Orquestador*, el *Ejecutor* o el *Enrutador de Agencias*. | Introduce una estructura intermedia (`IntentResult`) que debe mantenerse compatibilizada ante nuevas entidades de dominio. |
| **QA-01** *(Latencia Total de Respuesta >=800 ms)* | **Conseguido** | *Maintain Multiple Copies of Data*, *Reduce Computational Overhead* | Presupuesto completo en consulta de estado: Gateway ($\le 15\text{ ms}$) + sesión en caché ($\le 5\text{ ms}$) + clasificación NLU local ($\le 30\text{ ms}$) + lectura de itinerario cacheado ($\le 10\text{ ms}$) + persistencia sesión ($\le 5\text{ ms}$) = **$\approx 65\text{ ms}$** (muy por debajo del límite de $800\text{ ms}$). | Si en el futuro se configura un proveedor LLM remoto dentro del *Adaptador NLU*, la latencia de inferencia externa deberá acotarse mediante *timeouts* estrictos o *fallback* al clasificador local. |

### Revisión del Objetivo y Decisión de Continuidad

| Dimensión | Evaluación |
| :--- | :--- |
| **Logro del objetivo de la iteración** | **Conseguido.** Queda definida por completo la estructura interna del Asistente Virtual, cerrando todos los impulsores funcionales avanzados (`RF-08`) y de calidad (`QA-01`, `QA-03`, `QA-06`). |
| **Evaluación del propósito de diseño** | **Arquitectura completa para Segunda Entrega.** El diseño total (6 iteraciones y 13 ADRs) cubre tanto el sistema base como el módulo conversacional avanzado bajo enfoque *Spec-Driven*. |
| **Decisión de continuidad** | **Finalizar diseño e iniciar implementación del prototipo.** Se procede a actualizar `api/openapi.yaml` con los endpoints del asistente y construir el prototipo funcional verificable. |
