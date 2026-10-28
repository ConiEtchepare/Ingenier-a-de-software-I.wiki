# Iteración 1: Estructura Base y Patrón Arquitectónico Principal

En esta primera iteración se aplica el método ADD siguiendo estrictamente sus 7 pasos de diseño para establecer la estructura general del software "Trotamundos".

## Paso 1: Revisar Inputs
Antes de iniciar esta ronda de diseño, se verifican y revisan los impulsores arquitectónicos disponibles definidos en el Análisis Inicial:
* **Propósito de la ronda de diseño:** Definir la estructura base del sistema y la descomposición en elementos de nivel superior.
* **Requisitos funcionales principales:** RF-01 Procesamiento de Correo, RF-02 Filtros y Whitelists, RF-03 Integración con Terceros, RF-04 Gestión Manual, RF-05 Ciclo de Vida del Viaje, RF-06 Resolución de Problemas, RF-07 Analítica de Datos.
* **Escenarios de atributos de calidad:** QA-01 Performance, QA-02 Disponibilidad, QA-03 Escalabilidad, QA-04 Interoperabilidad, QA-05 Seguridad, QA-06 Evolucionabilidad, QA-07 Usabilidad.
* **Restricciones:** CON-01 Integración vía APIs Estándar, CON-02 Acceso y Privacidad de Correo, CON-03 Soporte Multi-Plataforma, CON-04 Despliegue Multiregión.
* **Preocupaciones:** CRN-01 Estructura Base del Sistema, CRN-02 Resiliencia ante APIs Externas, CRN-03 Gestión Segura de Delegación, CRN-04 Observabilidad y Monitoreo, CRN-05 Aislamiento de Carga Analítica.

## Paso 2: Establecimiento del Objetivo de la Iteración
* **Objetivo de la iteración:** Diseñar la arquitectura general y la descomposición modular del sistema para permitir escalabilidad ante picos masivos de tráfico, alta disponibilidad y aislamiento de fallas.
* **Impulsores seleccionados para esta iteración:**
  * **CRN-01:** Definir la estructura base del sistema y la estrategia de descomposición.
  * **QA-03:** Soportar 15 millones de cuentas y picos de uso marcados ante eventos disruptivos masivos sin colapsar el servicio.
  * **QA-02:** Garantizar operación continua con un máximo de 5 minutos por mes de inactividad no planificada.
  * **CON-03:** Exponer contratos e interfaces reutilizables para clientes Web y Móviles.

## Paso 3: Selección de los Elementos del Sistema a Refinar
Al tratarse de un desarrollo desde cero (greenfield), se establece el contexto del sistema y se selecciona el único elemento disponible para refinar mediante descomposición: el sistema "Trotamundos" en su totalidad.

## Paso 4: Identificación y Selección de los Conceptos de Diseño
### Patrones Arquitectónicos
* **Event-Driven Architecture (EDA) y Microservices Pattern:** Permite desacoplar los productores de eventos (ingesta de correos, notificaciones de aerolíneas) de los consumidores. Facilita la escalabilidad horizontal independiente de los módulos con mayor demanda sin sobredimensionar el núcleo.   
* **API Gateway Pattern:** Actúa como punto de entrada único. Centraliza autenticación, limita tasa de peticiones y adapta los contratos de datos para clientes Web y Móviles.   

### Tácticas de Atributos de Calidad 
A. Tácticas de Escalabilidad y Performance
* **Increase Resources:** Instanciación dinámica de réplicas de microservicios sin estado ante picos de demanda.   
* **Maintain Multiple Copies of Computation / Data:** Replicación de bases de datos y balanceo de carga para distribuir el tráfico transaccional.   
* **Manage Resource Demand:** Diferimiento de tareas pesadas (escaneo de correo y analítica) hacia colas de eventos asincrónicas para liberar el hilo principal de procesamiento web.   

B. Tácticas de Disponibilidad
* **Exception Control / Graceful Degradation:** Si el servicio de integración con una aerolínea o correo falla, el sistema degrada la funcionalidad mostrando la información en caché del itinerario en lugar de lanzar un error crítico al usuario.   
* **Removal from Service:** Aislamiento temporal de conectores de APIs externas caídas para prevenir el agotamiento de recursos del sistema.   

C. Táctica de Interoperabilidad y Modifiabilidad
* **Use an Intermediary:** Implementación de adaptadores/conectores como capa intermedia para aislar los modelos de datos internos de las diferencias de las APIs de terceros.

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades:
* **API Gateway (Puerta de Enlace de API):** Punto único de entrada al sistema. Asigna responsabilidades de ruteo, autenticación perimetral, terminación SSL, limitación de tasa (throttling) y adaptación de formatos de datos para los clientes Web y la Aplicación Móvil.
* **Servicio de Usuarios y Autenticación:** Gestión de identidades, perfiles de usuario y almacenamiento seguro de tokens de autorización.
* **Servicio Central de Itinerarios y Viajes:** Módulo principal del dominio para la consolidación de viajes, estado de reservas y listas de remitentes seguros (whitelists).
* **Servicio de Ingesta de Correos:** Componente asincrónico dedicado exclusivamente al sondeo, escaneo y extracción automática de reservas desde las casillas de correo electrónico.
* **Conectores de Proveedores de Viajes:** Capa de adaptadores aislados encargada de traducir los contratos heterogéneos de aerolíneas, hoteles y empresas de transporte hacia los modelos de datos internos del sistema.
* **Bus de Eventos:** Infraestructura de mensajería (Publicación/Suscripción) para la distribución desacoplada de eventos de dominio entre componentes.
* **Procesador de Datos Analíticos:** Consumidor en segundo plano que procesa y deriva métricas y tendencias hacia el Equipo de Datos.

### Definición de Interfaces y Contratos:
* Clientes <-> API Gateway: Protocolo HTTPS / REST definido mediante contratos de especificación formales (cumpliendo el enfoque Spec-Driven).
* Servicios <-> Bus de Eventos: Publicación y suscripción asincrónica mediante esquemas de eventos de datos estandarizados.
* Conectores <-> APIs Externas: Conexiones salientes HTTPS utilizando credenciales y delegación de permisos mediante protocolos estándar de autorización.

## Paso 6: Dibujo de vistas y documentación de decisiones de diseño

En este paso capturamos la representación visual de la estructura creada y registramos las decisiones importantes para facilitar su análisis y construcción futura.

### Vista de Módulos 
Esta vista muestra la estructura estática del sistema, ilustrando cómo el software de Trotamundos se descompone lógicamente en módulos o unidades de implementación independientes, sin detallar sus protocolos de comunicación en tiempo de ejecución:

```mermaid
flowchart TD
    Trotamundos["Sistema Trotamundos"]
    
    Trotamundos --> CapaPresentacion["Capa de Presentación"]
    CapaPresentacion --> ModWeb["Módulo Cliente Web"]
    CapaPresentacion --> ModMovil["Módulo Aplicación Móvil"]

    Trotamundos --> CapaNegocio["Módulos de Negocio (Microservicios)"]
    CapaNegocio --> ModAuth["Módulo de Usuarios y Autenticación"]
    CapaNegocio --> ModViajes["Módulo Central de Viajes"]
    CapaNegocio --> ModAnalitica["Módulo de Analítica de Datos"]

    Trotamundos --> CapaIntegracion["Módulos de Integración Externa"]
    CapaIntegracion --> ModCorreo["Módulo de Ingesta de Correo"]
    CapaIntegracion --> ModConectores["Módulo de Conectores de Proveedores"]
```
### Boceto de la Vista de Componentes y Conectores

```mermaid
flowchart TD
    ClientWeb["Cliente Web"] -- "HTTPS / REST (Spec-Driven)" --> Gateway["API Gateway"]
    ClientApp["Aplicación Móvil"] -- "HTTPS / REST (Spec-Driven)" --> Gateway

    subgraph "Backend Central (Microservicios)"
        Gateway --> AuthSvc["Servicio de Usuarios y Autenticación"]
        Gateway --> TripSvc["Servicio Central de Itinerarios y Viajes"]
        
        TripSvc --> EventBus(("Bus de Eventos (Broker Asincrónico)"))
        
        EmailSvc["Servicio de Ingesta de Correos"] -- "Eventos estandarizados" --> EventBus
        ProviderSvc["Conectores de Proveedores de Viajes"] -- "Eventos estandarizados" --> EventBus
        
        EventBus -- "Suscripción" --> TripSvc
        EventBus -- "Suscripción" --> AnalyticsSvc["Procesador de Datos Analíticos"]
    end

    subgraph "Sistemas Externos"
        EmailSvc <-->|"Autorización estándar y APIs"| ExternalEmail["Servicios de Correo"]
        ProviderSvc <-->|"APIs REST Estándar"| ExternalTravel["APIs de Proveedores"]
        AnalyticsSvc --> DataTeam["Equipo de Datos Interno"]
    end
```
### Registro de Decisiones de Diseño 
Para documentar la justificación detrás de las decisiones arquitectónicas tomadas, utilizamos explícitamente ADR para preservar el contexto de las decisiones.
Las resoluciones clave de esta iteración se registran bajo este formato:
* **ADR-01:** Adopción de la Arquitectura de Microservicios orientados a Eventos con API Gateway.

## Paso 7: Evaluación de Diseño
En este paso, se analiza el diseño parcial creado para verificar si aborda el objetivo establecido para la iteración y si mitiga los riesgos de mayor prioridad.

### Análisis del Diseño contra los Impulsores Seleccionados

* **CRN-01:** La Vista de Módulos define una división clara de responsabilidades, mientras que la Vista de C&C establece un patrón de Microservicios orientados a Eventos para la ejecución.
* **QA-03:** Se aplicaron las tácticas Increase Resources y Manage Resource Demand. El procesamiento asincrónico mediante el Bus de Eventos difiere la carga pesada, permitiendo absorber picos masivos de usuarios sin colapsar el núcleo del sistema.
* **QA-02:** Mediante tácticas las de aislamiento Graceful Degradation y Removal from Service en los Conectores de Proveedores, se aísla al sistema central de las caídas de las APIs de terceros, garantizando el acceso continuo al panel.
* **CON-03:** El uso de un API Gateway (táctica Use an Intermediary) unifica el consumo mediante contratos REST estandarizados (Spec-Driven), aislando la complejidad del backend y sirviendo a la Web y a la App Móvil. 

### Revisión del Objetivo de la Iteración y Propósito del Diseño
* **Logro del objetivo de la iteración:** El diseño actual es "lo suficientemente bueno" para satisfacer los factores críticos de la estructura global, abordando exitosamente los drivers de mayor prioridad (alta concurrencia y tolerancia a fallos externos).
* **Evaluación del propósito de diseño:** Aunque la estructura base de Trotamundos está definida, el diseño de la arquitectura no está terminado. El nivel de abstracción de la Vista de Módulos requiere mayor refinamiento interno para mitigar riesgos técnicos específicos de los componentes más complejos.
* **Decisión de continuidad:** Es necesario iterar. Se procederá con una Iteración 2 enfocada en refinar el módulo de "Ingesta de Correos", detallando la lógica de autorización delegada y la integración de APIs, para abordar los drivers pendientes de Seguridad (QA-05)y Privacidad de Correo (CON-02).