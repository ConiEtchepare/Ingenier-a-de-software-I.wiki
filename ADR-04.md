# ADR-04: Desacoplamiento y Configuración Dinámica para la Integración con Agencias

**Estado:** Aceptado

## Contexto y Problema
Como parte del requerimiento de Resolución de Problemas (RF-06), el sistema "Trotamundos" debe ser capaz de derivar los datos del itinerario del usuario hacia su agencia de viajes preferida. El sistema central debe interactuar con las APIs de múltiples agencias externas.

El desafío arquitectónico radica en la Evolucionabilidad (QA-06): el negocio requiere firmar convenios con nuevas agencias continuamente. Si la lógica de comunicación y las URLs de estas agencias se programan de manera fija dentro del Servicio Central, cada nueva agencia requerirá modificar el código núcleo, recompilar y redesplegar todo el sistema, violando los principios de alta cohesión y bajo acoplamiento.

## Suposiciones
* Las agencias de viajes exponen servicios web, pero cada una utiliza formatos de datos y reglas de autenticación propietarias y distintas entre sí.
* El núcleo de Trotamundos tiene un formato estándar unificado para representar los itinerarios internamente.

## Alternativas Consideradas

1. **Lógica Centralizada:** Incluir la lógica de derivación, las sentencias condicionales y las URLs de destino directamente en el módulo de operaciones CRUD de itinerarios. 
2. **Desacoplamiento y Configuración Externa:** Aplicar un conjunto de tácticas de modificabilidad que incluyan extraer la lógica a un nuevo módulo, aislar los formatos externos y extraer las credenciales/URLs a un archivo externo.

## Decisión 
Se opta por la Alternativa 2. Se implementará un Enrutador de Agencias separado del núcleo de itinerarios. Las comunicaciones con las agencias se realizarán a través de Adaptadores de Salida específicos. Además, las URLs y parámetros de conexión de cada agencia no estarán en el código, sino que se leerán en tiempo de ejecución desde un Archivo de Recursos/Configuración.

## Justificación 
* **Increase Cohesion:** Se aplica Split Module para separar las responsabilidades. El núcleo de itinerarios se dedica solo al CRUD, y el nuevo Enrutador se dedica solo a la derivación.
* **Reduce Coupling:** Se aplica la táctica Encapsulate mediante los Adaptadores de Salida. El enrutador central no conoce los formatos propietarios de las agencias; interactúa solo con la interfaz del adaptador, reduciendo el acoplamiento con sistemas externos.
* **Defer Binding:** Se aplica Configuration-Time Binding a través de Resource Files. Al externalizar las URLs y el estado (activo/inactivo) de las agencias en un archivo de configuración, se pospone el momento de enlace. El sistema puede apuntar a una nueva agencia simplemente editando el archivo de texto, sin tocar una sola línea de código fuente.

## Consecuencias e Implicaciones

### Positivas:
* **Evolucionabilidad Máxima:** Agregar una nueva agencia al sistema tiene un impacto nulo en el código principal. Solo requiere programar un nuevo adaptador y agregar una línea al archivo de configuración.
* **Despliegues Seguros:** Modificar o dar de baja una agencia que falla es inmediato modificando la configuración, evitando redespliegues críticos.

### Negativas:
* **Sobrecarga de Desarrollo Inicial:** Requiere construir la infraestructura base para leer configuraciones dinámicas y definir las interfaces abstractas de los adaptadores.
* **Proliferación de Componentes:** Con el tiempo, si Trotamundos se asocia con 50 agencias, habrá 50 pequeños submódulos adaptadores que deberán ser mantenidos o dados de baja si las agencias cambian sus APIs.
