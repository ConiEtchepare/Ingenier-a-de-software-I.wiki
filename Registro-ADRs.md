## ADR-01: Adopción de la Arquitectura de Microservicios orientados a Eventos con API Gateway

### Estado
Aceptado.

### Contexto y Problema 
El sistema "Trotamundos" se desarrollará desde cero para gestionar los itinerarios de viaje de una base proyectada de 15 millones de cuentas, con 2 millones de usuarios activos semanales. El sistema depende fuertemente de integraciones con plataformas de terceros que poseen tiempos de respuesta variables y son propensos a caídas.

El problema central es definir una estructura base que satisfaga los siguientes impulsores arquitectónicos críticos:
* **Escalabilidad (QA-03):** Soportar picos de alta demanda con distribución asimétrica.
* **Disponibilidad (QA-02):** Tolerar fallas en APIs externas sin afectar el núcleo del sistema, garantizando un máximo de 5 minutos de inactividad mensual.
* **Soporte Multi-Plataforma (CON-03):** Exponer contratos independientes de la plataforma y reutilizables para clientes Web y App Móvil.

### Suposiciones
* La infraestructura de despliegue permite la asignación dinámica de recursos y contenedores.
* El equipo de desarrollo e infraestructura tiene o puede adquirir las capacidades para gestionar la complejidad operativa de un sistema distribuido.
* Las integraciones con terceros se realizarán exclusivamente mediante protocolos estándar.

### Alternativas Consideradas
1. **Monolito Modular con Base de Datos Compartida:** Una única aplicación de gran tamaño dividida lógicamente en módulos, escalada de forma global (replicando toda la aplicación).
2. **Arquitectura de Microservicios orientados a Eventos con API Gateway:** Descomposición del sistema en servicios de alto nivel independientes, comunicados de forma asincrónica mediante un *Message Broker* (Bus de Eventos), con un Gateway como único punto de entrada.

### Decisión
Implementaremos una **Arquitectura de Microservicios orientados a Eventos**, utilizando un **API Gateway** como intermediario para los clientes externos. Los servicios con alto consumo de recursos publicarán eventos en el *message broker*, a los cuales se suscribirán los servicios centrales para procesarlos de forma asincrónica.

### Justificación
Se descarta el Monolito Modular porque el acoplamiento directo y sincrónico ante integraciones externas defectuosas podría generar cuellos de botella, derivando en fallas en cascada que derribarían todo el sistema, violando el driver de Disponibilidad (QA-02). Además, obligaría a escalar toda la aplicación solo para soportar los picos de ingesta de correos, desperdiciando recursos.

La opción seleccionada (Microservicios y Eventos) permite aplicar tácticas de aislamiento de fallos y escalamiento horizontal independiente solo en los nodos que lo necesiten. El API Gateway resuelve de forma nativa la restricción de servir a múltiples clientes (CON-03) centralizando la autenticación y adaptando los contratos, desacoplando a la Web y a la App del backend.

### Consecuencias e Implicaciones

**Positivas:**
* **Mejora la disponibilidad y resiliencia:** La caída del servicio de un proveedor de vuelos o del módulo de correos ya no impacta directamente al servicio central de viajes. El sistema degrada elegantemente.
* **Aumenta la escalabilidad eficiente:** Podemos instanciar más copias únicamente del "Servicio de Ingesta de Correos" ante picos masivos sin tocar el resto del sistema.
* **Centralización de contratos:** El API Gateway simplifica el consumo unificado para los equipos de frontend (Web y Móvil).

**Negativas:**
* **Aumenta la complejidad operacional y de infraestructura:** Se deben mantener, desplegar y monitorear nuevos componentes críticos (el message broker y el API Gateway), requiriendo trazabilidad distribuida.
* **Consistencia Eventual:** La consistencia de los datos entre el escaneo de un correo y su aparición en el panel se vuelve eventual (asincrónica) y no inmediata, lo que requiere un manejo adecuado en la interfaz de usuario.
* **Latencia de red:** La comunicación entre microservicios introduce latencia interna adicional frente a las llamadas en memoria de un monolito.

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