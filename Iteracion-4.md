# Iteración 4: Evolucionabilidad, Colaboración y Derivación a Agencias

En esta última iteración, el diseño se enfoca en expandir las capacidades funcionales del sistema (compartir itinerarios y enviarlos a agencias de viaje) sin comprometer su mantenibilidad a largo plazo. El objetivo es estructurar estas nuevas funcionalidades de modo que el sistema permanezca altamente evolucionable frente a futuros cambios en el negocio.

## Paso 2: Establecimiento de los Objetivos de la Iteración 
* **Objetivo de la iteración:** Diseñar el mecanismo de derivación de reservas hacia agencias de viaje externas, asegurando que la configuración y adición de nuevas agencias en el futuro no requiera modificar el código fuente del núcleo del sistema.
* **Impulsores seleccionados:**
  * **QA-06:** Facilitar la incorporación de nuevos convenios con agencias de viaje con un impacto nulo o mínimo en el resto del sistema.
  * **RF-06:** Integración con la agencia de viajes preferida del usuario.

## Paso 3: Elegir uno o más elementos del sistema para refinar
De la arquitectura general, continuamos refinando la capa de lógica de negocio asociada al Servicio Central de Itinerarios, separando su nueva responsabilidad:
* Lógica de Derivación (Agencias).

## Paso 4: Elegir uno o más conceptos de diseño que satisfagan los impulsores seleccionados
Para garantizar que el código se mantenga limpio y evolucionable (QA-06), aplicamos las siguientes tácticas de Modificabilidad:

### Tácticas de atributos de calidad 

A. Tácticas de Modificabilidad:
* **Split Module:** Dividir el módulo del Servicio Central para separar la responsabilidad de la derivación a agencias del resto de las operaciones CRUD de los itinerarios.
* **Encapsulate:** Encapsular los formatos de datos propietarios y las reglas específicas de cada agencia de viajes detrás de adaptadores, aislando al núcleo del sistema de los cambios externos.
* **Configuration-Time Binding / Resource Files:** En lugar de establecer las URLs de los endpoints en el código, los datos de conexión de las agencias se leerán desde un archivo de recursos o de configuración externa. Esto permite agregar nuevas agencias modificando solo un archivo, sin redesplegar el sistema.


