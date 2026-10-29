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

### Tácticas de atributos de calidad 

A. Tácticas de Modificabilidad:
* **Split Module:** Dividir el módulo del Servicio Central para separar la responsabilidad de la derivación a agencias del resto de las operaciones CRUD de los itinerarios.
* **Encapsulate:** Encapsular los formatos de datos propietarios y las reglas específicas de cada agencia de viajes detrás de adaptadores, aislando al núcleo del sistema de los cambios externos.
* **Configuration-Time Binding / Resource Files:** En lugar de establecer las URLs de los endpoints en el código, los datos de conexión de las agencias se leerán desde un archivo de recursos o de configuración externa. Esto permite agregar nuevas agencias modificando solo un archivo, sin redesplegar el sistema.

## Paso 5: Instanciación de los Componentes de Diseño

### Instanciación y Asignación de Responsabilidades
* **Enrutador de Agencias:** Componente nacido de aplicar la táctica Split Module, responsable exclusivamente de recibir la orden de derivación y coordinar el envío.
* **Registro de Agencias:** Archivo de recursos que contiene las URLs, credenciales y mapeos activos de las agencias de viaje asociadas.
* **Adaptadores de Salida:** Componentes instanciados para encapsular la lógica. Toman el itinerario y lo traducen al formato específico que espera la API de la agencia seleccionada.

### Definición de Interfaces
* Núcleo de Itinerarios <-> Enrutador de Agencias: Invocación interna DerivarItinerario(idViaje, idAgencia).
* Enrutador de Agencias <-> Registro de Agencias: Interfaz de lectura de configuración en tiempo de ejecución.
* Enrutador / Adaptadores <-> APIs de Agencias: Llamadas HTTP/REST de salida.

## Paso 6: Dibujo de Vistas y Decisiones de Diseño

### Vista de Módulos
```mermaid
flowchart TD
    ServicioCentral["Servicio Central de Itinerarios (Nivel 1)"]
    
    ServicioCentral --> ModCore["Submódulo Core Itinerarios (CRUD)"]
    ServicioCentral --> ModDeriv["Submódulo Enrutador de Agencias"]

    ModDeriv --> SubReg["Registro de Agencias (Configuración)"]
    ModDeriv --> SubAdapt1["Adaptador Agencia A (Encapsulado)"]
    ModDeriv --> SubAdapt2["Adaptador Agencia B (Encapsulado)"]
```

### Vista de Componentes y Conectores
```mermaid
flowchart TD
    Cliente["Cliente Web / App"]
    
    subgraph "Lógica de Negocio (Servicio Central)"
        Core["Instancia: Core de Itinerarios"]
        Enrutador["Enrutador de Agencias"]
        RegConfig[("Registro/Config (Runtime)")]
        Adaptadores["Adaptadores de Salida"]
    end
    
    %% Funcionalidad Derivación (RF-06)
    Cliente -- "1. Solicitar soporte / Enviar a Agencia" --> Core
    Core -- "2. Delega derivación" --> Enrutador
    Enrutador <-->|"3. Lee URL activa (Defer Binding)"| RegConfig
    Enrutador -- "4. Pasa datos estandarizados" --> Adaptadores
    
    %% Salida a Terceros
    Adaptadores -- "5. POST HTTP (Datos traducidos)" --> APIAgencias["APIs de Agencias de Viaje"]
```
### Registro de Decisiones de Diseño
* **ADR-04:** Desacoplamiento y Configuración Dinámica para la Integración con Agencias.


## Paso 7: Evolución del Diseño

### Análisis del Diseño contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Justificación Arquitectónica y Tácticas |
| :--- | :--- | :--- |
| **QA-06** | Conseguido | El uso de Configuration-Time Binding y Resource Files permite agregar agencias de viaje sin alterar el código fuente principal. Las tácticas Split Module y Encapsulate evitan que el código central del itinerario se acople a la lógica de ruteo y a los formatos de terceros. |
| **RF-06** | Conseguido | La arquitectura permite que el Enrutador de Agencias extraiga el itinerario y lo transmita de forma transparente hacia los sistemas externos de las agencias asociadas para la asistencia directa del usuario. |

### Revisión del Objetivo de la Iteración y Propósito del Diseño
* **Logro del objetivo de la iteración:** Se ha integrado la funcionalidad requerida garantizando el crecimiento comercial sin fricción técnica.
* **Evaluación del propósito de diseño:** Tras 4 iteraciones, el diseño aborda todos los impulsores arquitectónicos primarios basándose en tácticas estandarizadas.
* **Decisión de continuidad:** El diseño de la arquitectura general se considera completo y estable. No se requieren iteraciones adicionales. Aunque las primeras iteraciones de diseño fueron impulsadas principalmente por Atributos de Calidad (QA) para definir la estructura, seguridad y performance del sistema, todos los Requerimientos Funcionales Primarios (RF) han sido asignados y resueltos por los módulos resultantes de la arquitectura:

| ID | Requerimiento Funcional | Resolución Arquitectónica (Módulo / Iteración) |
| :--- | :--- | :--- |
| **RF-01** | Procesamiento de Correo | Resuelto en la **Iteración 2**. Responsabilidad asignada al *Submódulo Extractor de Entidades (Parser)*, el cual escanea y extrae los datos utilizando los tokens de OAuth. |
| **RF-02** | Filtros y Whitelists | Resuelto en la **Iteración 2**. Responsabilidad encapsulada dentro del *Servicio de Ingesta de Correos*, que descarta mensajes no deseados antes de publicarlos en el Bus de Eventos. |
| **RF-03** | Integración con Terceros | Resuelto en la **Iteración 2**. Satisfecho mediante la instanciación de los *Adaptadores de APIs (Intermediarios)* que unifican los formatos de aerolíneas y hoteles. |
| **RF-04** | Gestión Manual | Resuelto en la **Iteración 1 y 4**. El *API Gateway* expone los endpoints estándar para que los usuarios realicen operaciones CRUD directamente sobre el *Submódulo Core de Itinerarios*. |
| **RF-05** | Ciclo de Vida del Viaje | Resuelto en la **Iteración 1 y 3**. El *Servicio Central de Itinerarios* maneja el agrupamiento lógico, y la *Base de Datos Transaccional* actualiza el estado (archivado) basándose en las fechas del viaje. |
| **RF-06** | Resolución de Problemas | Resuelto en la **Iteración 4** como impulsor principal. Satisfecho mediante el *Enrutador de Agencias* y sus adaptadores de salida. |
| **RF-07** | Analítica de Datos | Resuelto en la **Iteración 3**. La responsabilidad de ejecutar consultas analíticas masivas fue derivada a la *Réplica de Analítica (OLAP)* para no penalizar el sistema. |