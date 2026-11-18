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

Para resolver los impulsores de esta iteración (CRN-01, QA-02, QA-03, CON-03), se comparan tres alternativas estructurales antes de seleccionar los patrones y tácticas definitivas:

### Evaluación y Comparación de Alternativas Arquitectónicas

| Criterio / Driver | Alternativa 1: Monolito Modular + Workers Asíncronos | Alternativa 2: Service-Based Architecture (Macroservicios + BD Compartida) | Alternativa 3: Microservicios Orientados a Eventos (EDA) + API Gateway |
| :--- | :--- | :--- | :--- |
| **Descripción** | Un único ejecutable modularizado en paquetes lógicos, apoyado en colas de trabajos para procesar correos. | División en 3 o 4 servicios grandes por dominio (Core, Ingesta, Analítica) compartiendo un clúster relacional central. | Servicios desacoplados por dominio con almacenamiento propio (*Database per Service*), comunicados vía *Message Broker* y expuestos por *API Gateway* único. |
| **Escalabilidad (`QA-03`)** | **Insuficiente:** Escala replicando toda la aplicación completa; satura el *pool* de conexiones a la BD ante picos de ingesta. | **Moderada:** Escala servicios por dominio, pero la BD compartida sufre contención de bloqueos (*locks*) durante disrupciones climáticas. | **Óptima:** Escalado horizontal independiente por servicio; el *Message Broker* absorbe ráfagas masivas sin afectar lecturas web. |
| **Disponibilidad (`QA-02`)** | **Riesgosa (~99,9%):** Un bloqueo de hilos o *memory leak* en el parser de correos tira todo el sistema ($>43\text{ min}$ caída/mes). | **Limitada (~99,95%):** Una caída o migración en la BD compartida deja inoperativos todos los dominios simultáneamente. | **Cumple ($\ge 99,988\%$):** Aislamiento de fallos (*bulkhead*); si cae Ingesta o Analítica, el panel sigue operando ($\le 5\text{ min}$ caída/mes). |
| **Costo y Complejidad** | **Bajo:** Un solo pipeline CI/CD y transacciones ACID en memoria. | **Medio:** Pocos servicios, pero acoplamiento de esquema en la BD. | **Alto:** Requiere orquestación de contenedores, observabilidad distribuida y gestión de consistencia eventual ($\le 5\text{ s}$). |

### Tácticas de Atributos de Calidad Seleccionadas 

Sobre la alternativa seleccionada, se instancian las siguientes tácticas:

* **Escalabilidad y Performance (QA-03):**
  * *Increase Resources:* Instancia dinámica de réplicas de microservicios sin estado ante picos de demanda.
  * *Maintain Multiple Copies of Computation / Data:* Replicación de bases de datos y balanceo de carga para distribuir el tráfico transaccional.
  * *Manage Resource Demand:* Diferimiento de tareas pesadas (escaneo de correo y analítica) hacia colas asíncronas para liberar los hilos de respuesta web.
* **Disponibilidad (QA-02):**
  * *Exception Control / Graceful Degradation:* Si falla la API de una aerolínea o proveedor de correo, el sistema sirve la última versión persistida del itinerario en lugar de devolver un error crítico.
  * *Removal from Service (Circuit Breaker):* Aislamiento temporal de conectores externos caídos para evitar el agotamiento de recursos.
* **Interoperabilidad y Modificabilidad (QA-04):**
  * *Use an Intermediary:* Capa de adaptadores para aislar el modelo canónico interno de Trotamundos frente a los cambios de formato de las APIs de terceros.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Microservicios Orientados a Eventos + API Gateway Único)**, complementada con las tácticas detalladas anteriormente. Se descartan las alternativas 1 y 2 porque el acoplamiento en el despliegue o en la base de datos impide garantizar el presupuesto máximo de $5\text{ minutos}$ de caída mensual ante picos climáticos o fallas de terceros (QA-02). El detalle completo de alternativas, pros, contras y trade-offs se documenta en [ADR-01](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-01) y [ADR-02](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-02).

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

    classDef root fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef layer fill:#e2e8f0,stroke:#64748b,color:#0f172a,font-weight:bold;
    classDef module fill:#f8fafc,stroke:#3b82f6,color:#0f172a;

    class Trotamundos root;
    class CapaPresentacion,CapaNegocio,CapaIntegracion layer;
    class ModWeb,ModMovil,ModAuth,ModViajes,ModAnalitica,ModCorreo,ModConectores module;
```

#### Leyenda – Vista de Módulos:
- Caja oscura (Sistema Trotamundos): Raíz del sistema bajo diseño.
- Cajas grises: Agrupaciones lógicas por responsabilidad arquitectónica (Presentación, Negocio e Integración).
- Cajas blancas con borde azul: Módulos de código independientes con límites de dominio bien definidos.
- Flecha: Relación estructural es parte de (descomposición estática de módulos).

### Vista de Componentes y Conectores

```mermaid
flowchart TD
    ClientWeb["Cliente Web"] -- "HTTPS / REST<br/>(Sincrónico)" --> Gateway["API Gateway<br/>(Clúster Activo-Activo)"]
    ClientApp["Aplicación Móvil"] -- "HTTPS / REST<br/>(Sincrónico)" --> Gateway

    subgraph Backend ["Frontera del Backend Central (Microservicios)"]
        Gateway -- "REST / gRPC" --> AuthSvc["Servicio de Usuarios y Autenticación"]
        Gateway -- "REST / gRPC" --> TripSvc["Servicio Central de Itinerarios y Viajes"]
        
        TripSvc -. "Publica eventos" .-> EventBus(("Bus de Eventos<br/>(Message Broker)"))
        EmailSvc["Servicio de Ingesta de Correos"] -. "Publica reservas" .-> EventBus
        ProviderSvc["Conectores de Proveedores"] -. "Publica actualizaciones" .-> EventBus
        
        EventBus -. "Consume (Async)" .-> TripSvc
        EventBus -. "Consume (Async)" .-> AnalyticsSvc["Procesador de Datos Analíticos"]
    end

    subgraph Externos ["Sistemas Externos"]
        EmailSvc <-->|"HTTPS / OAuth 2.0"| ExternalEmail["Proveedores de Correo<br/>(Gmail, Outlook)"]
        ProviderSvc <-->|"HTTPS / REST + Circuit Breaker"| ExternalTravel["APIs de Proveedores<br/>(Aerolíneas, Hoteles)"]
        AnalyticsSvc -. "Exportación batch/stream" .-> DataTeam["Equipo de Datos Interno"]
    end

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef gateway fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef service fill:#f1f5f9,stroke:#475569,color:#0f172a;
    classDef broker fill:#dcfce7,stroke:#16a34a,color:#14532d,font-weight:bold;
    classDef ext fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;

    class ClientWeb,ClientApp client;
    class Gateway gateway;
    class AuthSvc,TripSvc,EmailSvc,ProviderSvc,AnalyticsSvc service;
    class EventBus broker;
    class ExternalEmail,ExternalTravel,DataTeam ext;
```
#### Leyenda – Vista de Componentes y Conectores:

- Componentes azules: Aplicaciones cliente externas (Web y Móvil).
- Componente amarillo (API Gateway): Fachada de borde en alta disponibilidad que centraliza seguridad y enrutamiento.
- Componentes grises: Microservicios stateless desplegados en contenedores independientes.
- Nodo circular verde (Bus de Eventos): Infraestructura de mensajería asíncrona (Publish/Subscribe).
- Componentes rojos: Sistemas externos fuera del control operativo de Trotamundos.
- Flecha: Comunicación sincrónica petición-respuesta (HTTPS / REST / gRPC).
- Flecha punteada: Comunicación asíncrona basada en eventos a través del Message Broker.

### Registro de Decisiones de Diseño 

Las resoluciones arquitectónicas tomadas en esta iteración se encuentran documentadas bajo formato MADR con su respectivo análisis de alternativas, pros, contras y trade-offs:
- [ADR-01](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-02): Adopción de Microservicios Orientados a Eventos (EDA) como Estilo Arquitectónico Principal.
- [ADR-02](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-02): Uso de API Gateway Único frente a Backend for Frontend (BFF).

## Paso 7: Evaluación de Diseño

En este paso se analiza el diseño de la Iteración 1 frente a los impulsores seleccionados mediante estimaciones cuantitativas y análisis de *trade-offs*, verificando qué objetivos quedan resueltos y cuáles requieren refinamiento en rondas posteriores.

### Análisis del Diseño contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Tácticas Aplicadas | Estimación Cuantitativa y Justificación | Trade-offs y Riesgos Pendientes |
| :--- | :--- | :--- | :--- | :--- |
| **CRN-01** *(Estructura Base del Sistema)* | **Conseguido** | Descomposición modular por dominio + *Publish-Subscribe* | Se estructura el sistema en **5 microservicios** de dominio desacoplados, **1 API Gateway** y **1 Message Broker**, delimitando responsabilidades en la Vista de Módulos y de C&C. | Aumenta la complejidad operativa y exige implementar trazabilidad distribuida y monitoreo entre nodos. |
| **QA-03** *(Escalabilidad: 15M cuentas, 2M WAU y picos)* | **Conseguido** | *Increase Resources*, *Maintain Multiple Copies*, *Manage Resource Demand* | Asumiendo un pico del 30% de los 2M WAU (600.000 usuarios) concentrado en ventanas críticas de 4 horas, el sistema absorbe **$\approx 42\text{ usuarios activos/s}$** (**$250\text{–}400\text{ req/s}$** de lectura). El *Bus de Eventos* amortigua ráfagas de ingesta de correos sin competir por CPU/hilos con el *Core*. | Introduce **consistencia eventual** con una ventana de propagación de **$\le 5\text{ s}$** (aceptable frente al límite de $5\text{ min}$ de QA-01). |
| **QA-02** *(Disponibilidad: $\le 5\text{ min}$ caída/mes)* | **Parcialmente conseguido** | *Removal from Service (Circuit Breaker)*, *Exception Control (Graceful Degradation)* | $5\text{ min}$ en un mes de $43.200\text{ min}$ exige **$\ge 99,988\%$** de disponibilidad[cite: 3]. El despliegue activo-activo del Gateway, el aislamiento de fallos (*bulkhead*) y los *Circuit Breakers* protegen al *Core* ante caídas de terceros. | **Pendiente:** Falta definir el *failover* de bases de datos, almacenamiento en caché y despliegue multirregión (CON-04) para asegurar que la capa de datos no consuma el margen de $5\text{ min}$. |
| **CON-03** *(Soporte Multi-Plataforma)* | **Conseguido** | *Use an Intermediary* (API Gateway + contratos OpenAPI) | El *API Gateway* único expone un contrato REST unificado para Web y App Móvil, consumiendo un presupuesto de latencia de **$\le 15\text{ ms}$** por salto y dejando **$\ge 785\text{ ms}$** disponibles sobre el límite de $800\text{ ms}$ en Web (QA-01). | Se resigna la personalización extrema de *payloads* por dispositivo que daría un BFF separado a cambio de evitar duplicar mantenimiento. |

### Revisión del Objetivo y Decisión de Continuidad

| Dimensión | Evaluación |
| :--- | :--- |
| **Logro del objetivo de la iteración** | **Satisfactorio para la estructura base.** Se logró aislar los flujos síncronos del panel de las cargas asíncronas de ingesta y analítica, absorbiendo picos de tráfico sin punto único de falla en el cómputo. |
| **Evaluación del propósito de diseño** | **Arquitectura en progreso.** La disponibilidad global (QA-02) queda parcialmente cubierta hasta resolver la persistencia y replicación de datos, y aún restan refinar los mecanismos de seguridad delegada e interoperabilidad externa. |
| **Decisión de continuidad** | **Continuar iterando (Iteración 2).** Se avanza al refinamiento de los módulos de **Ingesta de Correos** y **Conectores de Proveedores**, atacando los drivers de **Seguridad y Privacidad (QA-05, CON-02)**, **Interoperabilidad (QA-04, CON-01)** y **Evolucionabilidad (QA-06)**. |