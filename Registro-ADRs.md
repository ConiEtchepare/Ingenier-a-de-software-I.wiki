# ADR-01: Adopción de la Arquitectura de Microservicios orientados a Eventos con API Gateway

### Estado: Aceptado.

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
* **Aumenta la complejidad operacional y de infraestructura:** Se deben mantener, desplegar y monitorear nuevos componentes críticos (el *message broker* y el API Gateway), requiriendo trazabilidad distribuida.
* **Consistencia Eventual:** La consistencia de los datos entre el escaneo de un correo y su aparición en el panel se vuelve eventual (asincrónica) y no inmediata, lo que requiere un manejo adecuado en la interfaz de usuario.
* **Latencia de red:** La comunicación entre microservicios introduce latencia interna adicional frente a las llamadas en memoria de un monolito.