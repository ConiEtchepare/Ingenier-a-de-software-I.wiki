# Iteración 2: Refinamiento de Integraciones Externas y Seguridad

## Paso 2: Establecimiento del Objetivo de la Iteración 
* **Objetivo de la iteración:** Diseñar el mecanismo seguro de autorización y estandarización de datos para la integración con servicios de terceros, garantizando que la información esté disponible para el usuario en un tiempo máximo de 5 minutos.   
* **Impulsores seleccionados:**
  * **QA-05 y CON-02:** Validar credenciales y garantizar el acceso delegado a los correos sin comprometer las contraseñas reales.
  * **QA-04:** Consumir e interpretar datos provenientes de múltiples APIs propietarias exponiendo un modelo de datos unificado.
  * **QA-01:** Garantizar que desde que un correo o actualización llega, el sistema lo procese y lo deje disponible en menos de 5 minutos.

## Paso 3: Selección de los Elementos del Sistema a Refinar
De la arquitectura base definida en la Iteración 1, seleccionamos los siguientes componentes para refinarlos internamente:   
* Servicio de Ingesta de Correos.
* Conectores de Proveedores de Viajes.

## Paso 4: Identificación y Selección de los Conceptos de Diseño

### Tácticas de Atributos de Calidad

A. Tácticas de Seguridad

* **Authorize Access:** Uso del estándar OAuth 2.0. El sistema obtendrá un Token de Acceso para leer correos sin conocer la contraseña del usuario.
* **Limit Access:** El alcance del token será estrictamente de lectura y solo el Servicio de Ingesta tendrá acceso a las claves de desencriptación.

B. Tácticas de Interoperabilidad 
* **Use an Intermediary:** Implementación de conectores dedicados que traducen los formatos propietarios de cada aerolínea (XML, JSON) al esquema de eventos estandarizado de Trotamundos.

C. Tácticas de Performance
* **Introduce Concurrency:** Se implementará un Worker Pool (conjunto de hilos concurrentes) para procesar múltiples correos en paralelo, reduciendo drásticamente el tiempo de ejecución frente a un procesamiento secuencial.
* **Maintain Multiple Copies of Computations:** Se desplegarán varias instancias (réplicas) del servicio extractor para procesar grandes volúmenes de correos de forma simultánea, absorbiendo los picos de carga y garantizando la frescura de 5 minutos.

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades
* **Gestor de Autorización:** Responsable del flujo de consentimiento, almacenamiento seguro y rotación/refresco automático de tokens.
* **Pool de Sondeo Concurrente:** Conjunto de hilos concurrentes que consultan activamente las casillas de correo, aplicando la táctica Introduce Concurrency para procesar múltiples cuentas en paralelo y asegurar el SLA de 5 minutos.
* **Extractor y Traductor:** Submódulo sin estado, desplegado en múltiples instancias, que extrae entidades de los correos/APIs y traduce los formatos propietarios al esquema de eventos estandarizado del sistema.

### Definición de Interfaces
* Gestor de Autorización <-> Pool de Sondeo: Interfaz en memoria (llamadas a métodos internos o paso de variables) donde el Gestor provee el Token de Acceso válido para que el Pool pueda operar.
* Pool / Adaptadores <-> APIs de Terceros: Conexiones HTTP salientes estrictamente gobernadas por OAuth 2.0 para correos, y tokens de API (API Keys) para aerolíneas.
* Extractor <-> Bus de Eventos: Interfaz asincrónica de publicación donde el Extractor empuja mensajes estructurados hacia el Message Broker.

## Paso 6: Dibujo de Vistas y Documentación de Decisiones de Diseño 

Para esta segunda iteración, capturamos las representaciones visuales del refinamiento realizado sobre los componentes de integración. Al igual que en la iteración anterior, se esbozan dos vistas complementarias para ilustrar tanto la estructura estática como el comportamiento en tiempo de ejecución.

### Vista de Módulos

```mermaid
flowchart TD
    CapaIntegracion["Capa de Integración Externa (Nivel 1)"]
    
    CapaIntegracion --> ModIngesta["Módulo de Ingesta de Correo (Nivel 2)"]
    CapaIntegracion --> ModConectores["Módulo de Conectores de Proveedores (Nivel 2)"]

    ModIngesta --> SubOAuth["Submódulo Gestor de Autorización (OAuth)"]
    ModIngesta --> SubSondeo["Submódulo Pool de Sondeo"]
    ModIngesta --> SubParser["Submódulo Extractor y Traductor"]

    ModConectores --> SubAerolineas["Submódulo Adaptador de Aerolíneas (Intermediary)"]
    ModConectores --> SubHoteles["Submódulo Adaptador de Hoteles (Intermediary)"]
```

### Vista de Componentes y Conectores
```mermaid
flowchart TD
    subgraph "Servicio de Ingesta de Correos (Instancias de Ejecución)"
        OAuthMgr["Instancia: Gestor OAuth"]
        WorkerPool["Worker Pool (Hilos Concurrentes)"]
        Parser["Parser (Múltiples Instancias)"]
        
        OAuthMgr -- "Inyección de Token" --> WorkerPool
        WorkerPool -- "Paso de parámetros en memoria" --> Parser
    end

    subgraph "Conectores de Proveedores"
        Adapter["Instancias: Adaptadores de APIs"]
    end
    
    EventBus(("Bus de Eventos (Message Broker)"))

    %% Flujos de publicación asincrónica
    Parser -- "Mensaje AMQP: ReservaExtraida" --> EventBus
    Adapter -- "Mensaje AMQP: EstadoTraducido" --> EventBus

    %% Conexiones Externas (Protocolos)
    WorkerPool <-->|"Llamadas HTTP/REST (Auth: OAuth 2.0)"| Gmail["APIs de Correo (Gmail/Outlook)"]
    Adapter <-->|"Llamadas HTTP/REST (Formatos Propietarios)"| APIsExt["APIs de Aerolíneas/Hoteles"]
```
### Registro de Decisiones de Diseño
Las resoluciones clave de esta iteración, que mitigan los riesgos de privacidad, formatos heterogéneos y tiempos de latencia, se registran formalmente:
* **ADR-02:** Estrategia de Ingesta Concurrente con seguridad OAuth 2.0 y Capa Anticorrupción.

