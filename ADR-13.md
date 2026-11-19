## ADR-13: Política Híbrida de Escalamiento a Agencias Basada en Complejidad y Umbral de Confianza

### Estado
Aceptado.

### Contexto y Problema
De acuerdo con el requerimiento avanzado (RF-08), el asistente virtual debe resolver consultas de estado y problemas menores en primer nivel, delegando únicamente los casos complejos a la agencia de viajes preferida del usuario (RF-06). Es necesario definir el mecanismo arquitectónico que gobierna esa transición evitando tanto derivaciones innecesarias (que saturan a las agencias) como bloqueos donde el bot no puede resolver un incidente crítico.

### Suposiciones
* El *Enrutador de Agencias* (Iteración 4) ya expone una interfaz desacoplada para enviar itinerarios hacia la agencia preferida del usuario.

### Alternativas Consideradas

1. **Escalamiento Únicamente por Solicitud Explícita del Usuario:** El bot nunca deriva automáticamente; solo transfiere si el usuario presiona un botón de "Hablar con agencia".
   * *Pros:* Lógica de decisión trivial en el asistente.
   * *Contras:* Genera frustración cuando el bot no entiende un problema complejo o repite respuestas estándar ante una emergencia de viaje.

2. **Ejecución Autónoma Sin Límites por el Asistente:** Permitir que el bot intente cancelar o reemitir pasajes complejos directamente sin involucrar a la agencia.
   * *Pros:* Automatización total sin intervención externa.
   * *Contras:* Incumple la restricción funcional de delegar casos complejos (RF-08) y expone a errores críticos en tarifas o penalidades que requieren gestión de la agencia (RF-06).

3. **Gestor de Escalamiento por Categoría de Complejidad y Umbral de Confianza (< 0,75):** Un submódulo dedicado evalúa dos reglas: (a) si la intención pertenece a operaciones complejas (cancelaciones con penalidad, pérdida de conexión, reclamos), o (b) si la confianza del Adaptador NLU es menor a 0,75 tras un intento de aclaración, invoca automáticamente al Enrutador de Agencias adjuntando el resumen de la sesión.
   * *Pros:* Garantiza resolución rápida en primer nivel para consultas simples y transición fluida con contexto completo hacia la agencia preferida en casos complejos (RF-08, RF-06); reutiliza el 100% de los adaptadores de salida de la Iteración 4.
   * *Contras:* Requiere ajustar el umbral de confianza (0,75) y el catálogo de intenciones complejas según métricas reales de uso.

### Decisión
Implementaremos un **Gestor de Escalamiento Basado en Complejidad de Intención y Umbral de Confianza (< 0,75) conectado al Enrutador de Agencias (Opción 3)**.

### Justificación
Se descartan las opciones 1 y 2 porque o bien dejan atrapado al usuario ante emergencias o exceden el alcance seguro del soporte automatizado. La Opción 3 cierra de forma natural la integración entre el Asistente Virtual y el Enrutador de Agencias diseñado en la Iteración 4.