# Iteración 6: Refinamiento Interno del Asistente Virtual – Intenciones y Escalamiento

En esta sexta y última iteración, el diseño hace un "zoom" interno sobre el **Servicio de Asistente Virtual** definido en la Iteración 5. El objetivo es estructurar sus submódulos internos para interpretar las intenciones del usuario sin acoplar el sistema a un proveedor de inteligencia artificial o motor de lenguaje específico (QA-06), resolver operaciones simples de consulta o reprogramación menor, y derivar automáticamente los casos complejos hacia el *Enrutador de Agencias* (RF-8 y RF-06).

## Paso 2: Establecimiento del Objetivo de la Iteración
* **Objetivo de la iteración:** Descomponer el *Servicio de Asistente Virtual* en submódulos cohesivos que separen la orquestación de diálogo, la clasificación de intenciones encapsulada y la política de escalamiento hacia agencias.
* **Impulsores seleccionados:**
  * **RF-8 y RF-06:** Resolución autónoma vs. derivación inteligente a agencias.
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
| **Control y Seguridad de Escalamiento (`RF-8`, `RF-06`)** | **Rígido:** Falla ante phrasing ambiguo y no adjunta contexto estructurado al derivar. | **Riesgoso:** Puede alucinar reprogramaciones complejas o ejecutar cambios sin confirmación explícita del usuario. | **Óptima:** Las acciones están gobernadas por políticas determinísticas; si la confianza es baja ($< 0,75$) o el caso es complejo, escala de forma segura al *Enrutador de Agencias*. |
| **Latencia (`QA-01`)** | **Muy baja ($\approx 5\text{ ms}$):** Pero limitada a coincidencias exactas. | **Alta ($800\text{–}2500\text{ ms}$):** Penaliza consultas simples de estado por encima del umbral de $800\text{ ms}$. | **Óptima ($\le 50\text{ ms}$ en clasificación local):** Mantiene el tiempo total en **$\approx 85\text{–}150\text{ ms}$** ($\ll 800\text{ ms}$). |

### Tácticas de Atributos de Calidad Seleccionadas

* **Tácticas de Modificabilidad y Evolucionabilidad (QA-06):**
  * *Split Module:* División interna del *Servicio de Asistente Virtual* en tres responsabilidades claras: *Orquestador Conversacional*, *Adaptador NLU* y *Gestor de Escalamiento*.
  * *Encapsulate / Use an Intermediary:* Encapsulamiento del motor de clasificación de intenciones detrás de una interfaz estándar IntentClassifier, permitiendo intercambiar un clasificador ligero local por un LLM externo mediante configuración.
* **Tácticas de Interoperabilidad y Fiabilidad Funcional (RF-8, RF-06):**
  * *Abstract Common Services:* Reutilización directa de la interfaz DerivarItinerario(idViaje, idAgencia, resumenContexto) del *Enrutador de Agencias* para transferir casos complejos sin duplicar lógica de adaptadores externos.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Orquestador de Flujo + Adaptador NLU Encapsulado + Gestor de Escalamiento por Umbral)**, descartando el script monolítico por rigidez (QA-06) y el agente LLM sin restricciones por latencia (QA-01) y riesgo operativo en modificaciones de reservas. Las resoluciones de esta iteración se documentan en [ADR-12](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-12) y [ADR-13](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-13).