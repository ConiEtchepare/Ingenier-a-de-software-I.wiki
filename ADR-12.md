## ADR-12: Encapsulamiento del Motor de Procesamiento de Lenguaje mediante Adaptador NLU

### Estado
Aceptado.

### Contexto y Problema
El *Servicio de Asistente Virtual* debe interpretar mensajes en lenguaje natural para identificar si el usuario consulta un estado, solicita una reprogramación menor o requiere ayuda compleja. El sistema necesita operar con baja latencia en el prototipo y en consultas simples (QA-01), pero manteniendo la capacidad de evolucionar hacia motores NLU o modelos LLM más sofisticados en el futuro sin reescribir la lógica de negocio (QA-06).

### Suposiciones
* Todas las capacidades del asistente pueden mapearse a un conjunto finito y bien definido de intenciones y entidades de dominio.

### Alternativas Consideradas

1. **Reglas y Expresiones Regulares Acopladas al Controlador:** Analizar el texto directamente con condicionales dentro del manejador HTTP del chat.
   * *Pros:* Implementación inmediata sin abstracciones adicionales.
   * *Contras:* Viola QA-06; mezclar el parsing de texto con la ejecución de negocio dificulta las pruebas unitarias y obliga a modificar el orquestador si se incorpora un modelo de IA.

2. **Dependencia Directa de una API de LLM Externa en el Orquestador:** Invocar directamente el SDK de un proveedor externo de LLM en cada mensaje.
   * *Pros:* Alta comprensión de lenguaje libre sin entrenar reglas manuales.
   * *Contras:* Acopla el núcleo del servicio a un proveedor externo (QA-06), introduce latencias de $800\text{–}2500\text{ ms}$ que incumplen QA-01 en consultas rápidas y genera costos por token en preguntas triviales.

3. **Patrón Adapter (Adaptador NLU) con Contrato Interno Normalizado:** Definir una interfaz interna IntentClassifier que retorna una estructura estándar (IntentResult con intención, entidades y confianza), encapsulando el motor concreto (clasificador determinístico/local o LLM).
   * *Pros:* **0 cambios** en el orquestador al reemplazar o combinar motores (QA-06); clasificación local en **$\le 30\text{ ms}$** cumpliendo el presupuesto de $800\text{ ms}$ (QA-01); facilita pruebas determinísticas en el prototipo.
   * *Contras:* Exige mantener actualizada la interfaz IntentResult cuando se incorporan nuevas categorías de intenciones al negocio.

### Decisión
Implementaremos un **Adaptador NLU Encapsulado detrás de una Interfaz Interna Normalizada (Opción 3)**.

### Justificación
Se descartan las reglas acopladas por baja mantenibilidad y la llamada directa a LLM por latencia y dependencia de proveedor. El *Adaptador NLU* asegura evolucionabilidad (QA-06) y velocidad de respuesta (QA-01).