## ADR-02: Implementación de Seguridad Delegada (OAuth 2.0) y Capa Anticorrupción (Adaptadores) para Integraciones Externas

### Estado 
Aceptado

### Contexto y Problema 
El sistema "Trotamundos" debe integrarse con servicios de terceros para extraer automáticamente la información de los viajes. Por un lado, necesita leer las bandejas de entrada de los usuarios. Por otro, debe consultar el estado de los vuelos y reservas en múltiples plataformas de aerolíneas y hoteles, cada una con formatos de datos propietarios y heterogéneos.

El problema central es definir el mecanismo de integración que satisfaga los siguientes impulsores arquitectónicos:
* **CON-02 y QA-05:** Garantizar el acceso a la información personal de los correos sin comprometer las credenciales (contraseñas) de los usuarios, limitando el alcance del acceso.
* **QA-04:** Consumir y unificar datos provenientes de múltiples APIs externas para exponer un modelo de dominio estandarizado hacia el núcleo del sistema.

### Suposiciones
* Los proveedores de correo de los usuarios soportan flujos estándar de delegación de autorización (OAuth 2.0).
* Las estructuras de datos de los proveedores de viajes, aunque diferentes entre sí, contienen los atributos mínimos necesarios para consolidar un itinerario.

### Alternativas Consideradas

**Para la Seguridad (Ingesta de Correos):**
1. **Almacenamiento de Credenciales:** Solicitar al usuario su contraseña de correo y almacenarla encriptada en la base de datos de Trotamundos para conectarse vía IMAP.
2. **Delegación de Autorización (OAuth 2.0):** Implementar el flujo de Authorization Code, donde el usuario otorga permisos temporales a Trotamundos mediante un Access Token, sin revelar su contraseña.

**Para la Interoperabilidad (APIs de Viajes):**
1. **Integración Directa:** El Servicio Central de Viajes se encarga de llamar a cada API externa y contiene la lógica para parsear las diferentes respuestas.
2. **Uso de Intermediarios (Patrón Adapter / Capa Anticorrupción):** Crear submódulos conectores independientes que se encarguen de llamar a las APIs y traducir sus formatos al esquema de eventos interno de Trotamundos.

### Decisión 
Implementaremos OAuth 2.0 como estándar exclusivo para el acceso a las casillas de correo de los usuarios, restringiendo los alcances a solo lectura. Además, construiremos una Capa Anticorrupción (Adaptadores) aislando la lógica de comunicación externa en conectores dedicados que actuarán como intermediarios entre los proveedores de viajes y el Bus de Eventos del sistema.

### Justificación 
Se descarta absolutamente el almacenamiento de contraseñas de los usuarios debido a que viola normativas básicas de seguridad e incumple directamente la restricción CON-02 y QA-05. OAuth 2.0 mitiga el riesgo de filtración masiva de cuentas de correo en caso de una vulnerabilidad en Trotamundos.

Respecto a la interoperabilidad, se descarta la integración directa en el Servicio Central porque acoplaría fuertemente la lógica de negocio a los esquemas externos. Si una aerolínea cambia su API, habría que modificar y redesplegar el núcleo del sistema. El uso de adaptadores asegura que los cambios externos solo afecten al conector específico, enviando siempre datos limpios y estandarizados al resto de la arquitectura.

### Consecuencias e Implicaciones

**Positivas:**
* **Alta Seguridad y Confianza:** Cumplimiento total de los estándares de privacidad, lo que facilita la adopción por parte de los usuarios al no tener que entregar sus claves.
* **Aislamiento de Cambios:** La Capa Anticorrupción protege al sistema central. Agregar una nueva aerolínea o adaptar un cambio en una API existente solo requiere modificar o agregar un pequeño módulo adaptador.
* **Modelo de Dominio Limpio:** El núcleo del sistema trabaja únicamente con el esquema estandarizado de Trotamundos, sin conocer detalles de XML o JSON de terceros.

**Negativas:**
* **Mayor esfuerzo inicial de desarrollo:** Se requiere programar la infraestructura del Gestor OAuth y construir un adaptador por cada proveedor de viajes integrado.
* **Dependencia de registros externos:** Requiere registrar y verificar la aplicación "Trotamundos" en las consolas de desarrolladores para que aprueben los permisos de OAuth.