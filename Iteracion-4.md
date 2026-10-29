# Iteración 4: Evolucionabilidad, Colaboración y Derivación a Agencias

En esta última iteración, el diseño se enfoca en expandir las capacidades funcionales del sistema (compartir itinerarios y enviarlos a agencias de viaje) sin comprometer su mantenibilidad a largo plazo. El objetivo es estructurar estas nuevas funcionalidades de modo que el sistema permanezca altamente evolucionable frente a futuros cambios en el negocio.

## Paso 2: Establecimiento de los Objetivos de la Iteración 
* **Objetivo de la iteración:** Diseñar el mecanismo de derivación de reservas hacia agencias de viaje externas, asegurando que la configuración y adición de nuevas agencias en el futuro no requiera modificar el código fuente del núcleo del sistema.
* **Impulsores seleccionados:**
  * **QA-06:** Facilitar la incorporación de nuevos convenios con agencias de viaje con un impacto nulo o mínimo en el resto del sistema.
  * **RF-06:** Integración con la agencia de viajes preferida del usuario.

