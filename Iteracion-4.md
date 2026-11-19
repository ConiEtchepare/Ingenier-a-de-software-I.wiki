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

## Paso 4: Identificación y Selección de los Conceptos de Diseño

Para resolver los impulsores seleccionados (QA-06 y RF-06), se comparan alternativas arquitectónicas para la gestión de convenios y el envío de itinerarios hacia agencias externas:

### Evaluación y Comparación de Alternativas Arquitectónicas

| Criterio / Driver | Alternativa 1: Lógica Hardcodeada en el Core de Itinerarios | Alternativa 2: Webhook Genérico Único sin Transformación | Alternativa 3: Enrutador Desacoplado + Registro en Runtime + Adaptadores de Salida |
| :--- | :--- | :--- | :--- |
| **Descripción** | Incluir condicionales por agencia, URLs y mapeos JSON/XML directamente dentro del servicio CRUD de itinerarios. | Enviar un payload único estándar por HTTP POST a cualquier agencia registrada en base de datos, delegando el mapeo a la agencia. | Separar un *Enrutador de Agencias* que lee parámetros en *runtime* desde un *Registro de Agencias* y delega el formato a *Adaptadores de Salida*. |
| **Evolucionabilidad (`QA-06`)** | **Crítica (Incumple):** Agregar o modificar una agencia obliga a editar el *Core*, recompilar y redesplegar el servicio crítico. | **Alta en código, baja en adopción:** No requiere tocar código, pero exige que todas las agencias externas adapten sus sistemas a Trotamundos. | **Óptima:** Incorporar una agencia estándar solo requiere alta en el *Registro* (sin redespliegue); agencias con formatos propios se encapsulan en adaptadores aislados. |
| **Integración con Agencia Preferida (`RF-06`)** | **Funcional pero rígida:** Soporta formatos específicos pero acopla tiempos de entrega a los despliegues del núcleo. | **Limitada:** Falla con agencias tradicionales o sistemas GDS que exigen esquemas propietarios estrictos. | **Óptima:** Permite seleccionar la agencia preferida del usuario y traducir el itinerario al contrato exacto esperado por cada convenio. |
| **Aislamiento de Fallos** | **Bajo:** Un error o lentitud en la API de una agencia impacta directamente en el módulo CRUD principal. | **Medio:** Desacopla el formato, pero requiere control de reintentos por destino. | **Alto:** El *Enrutador* y los *Adaptadores* aíslan la comunicación saliente del núcleo transaccional. |

### Tácticas de Atributos de Calidad Seleccionadas

* **Tácticas de Modificabilidad y Evolucionabilidad (QA-06):**
  * *Split Module:* Dividir el módulo del Servicio Central de Itinerarios para separar la responsabilidad de la derivación a agencias (Enrutador de Agencias) del resto de las operaciones CRUD de los itinerarios.
  * *Encapsulate:* Encapsular los formatos de datos propietarios y las reglas de autenticación/mapeo específicas de cada agencia de viajes detrás de Adaptadores de Salida, aislando al núcleo del sistema de los cambios externos.
  * *Configuration-Time / Runtime Binding (Resource Files):* En lugar de establecer las URLs de los endpoints, timeouts y credenciales en el código fuente, los parámetros de conexión de las agencias se leen dinámicamente desde un Registro de Agencias externo, permitiendo dar de alta nuevos convenios sin redesplegar el sistema.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Enrutador de Agencias desacoplado + Registro de Configuración Dinámica + Adaptadores de Salida encapsulados)**, descartando la codificación directa en el Core por violar QA-06, y descartando el webhook genérico único por limitar la integración con agencias que poseen esquemas propietarios (RF-06). El análisis detallado de cada decisión se documenta en [ADR-08](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-08) y [ADR-09](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-09).

---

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

    classDef l1 fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef l2 fill:#e2e8f0,stroke:#64748b,color:#0f172a,font-weight:bold;
    classDef sub fill:#f8fafc,stroke:#3b82f6,color:#0f172a;

    class ServicioCentral l1;
    class ModCore,ModDeriv l2;
    class SubReg,SubAdapt1,SubAdapt2 sub;
```

#### Leyenda – Vista de Módulos (Iteración 4):
- Caja oscura: Componente central refinado.
- Cajas grises: Submódulos separados mediante Split Module (operaciones CRUD vs. derivación a agencias).
- Cajas blancas con borde azul: Componentes especializados de configuración dinámica y adaptadores encapsulados por agencia.
- Flecha: Relación estructural es parte de (descomposición jerárquica).

### Vista de Componentes y Conectores

```mermaid
flowchart TD
    Cliente["Cliente Web / App"]
    
    subgraph CoreSvc ["Lógica de Negocio (Servicio Central)"]
        Core["Instancia: Core de Itinerarios"]
        Enrutador["Enrutador de Agencias"]
        RegConfig[("Registro / Config<br/>(Runtime Binding)")]
        Adaptadores["Adaptadores de Salida<br/>(Encapsulados)"]
    end
    
    %% Funcionalidad Derivación (RF-06)
    Cliente -- "1. Solicitar soporte / Enviar a Agencia (HTTPS)" --> Core
    Core -- "2. Delega derivación (DerivarItinerario)" --> Enrutador
    Enrutador <-->|"3. Lee URL y parámetros activos (Runtime)"| RegConfig
    Enrutador -- "4. Pasa itinerario canónico" --> Adaptadores
    
    %% Salida a Terceros
    Adaptadores -- "5. POST HTTPS (Contrato traducido)" --> APIAgencias["APIs de Agencias de Viaje"]

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef service fill:#f1f5f9,stroke:#475569,color:#0f172a;
    classDef config fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef ext fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;

    class Cliente client;
    class Core,Enrutador,Adaptadores service;
    class RegConfig config;
    class APIAgencias ext;
```
#### Leyenda – Vista de Componentes y Conectores (Iteración 4):
- Componente azul: Aplicaciones cliente (Web y Móvil).
- Componentes grises: Instancias de ejecución desacopladas dentro del dominio de itinerarios.
- Cilindro amarillo (Registro / Config): Recurso de configuración externa consultado dinámicamente en runtime.
- Componente rojo: Sistemas externos de agencias de viaje asociadas.
- Flecha: Comunicación sincrónica de delegación, lectura de configuración y envío HTTP saliente.

### Registro de Decisiones de Diseño
Las resoluciones clave de esta iteración se registran de forma independiente por decisión bajo formato MADR:
- [ADR-08](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-08): Separación Modular (Split Module) y Configuración en Tiempo de Ejecución (Runtime Binding) para Alta de Agencias.
- [ADR-09](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-09): Encapsulamiento de Contratos de Agencias mediante Adaptadores de Salida Desacoplados.

## Paso 7: Evaluación de Diseño

### Análisis Cuantitativo contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Tácticas Aplicadas | Estimación Cuantitativa y Justificación | Trade-offs y Riesgos Pendientes |
| :--- | :--- | :--- | :--- | :--- |
| **QA-06** *(Evolucionabilidad e Incorporación de Convenios)* | **Conseguido** | *Split Module*, *Configuration-Time / Runtime Binding*, *Encapsulate* | **0 modificaciones y 0 redespliegues del Core** para dar de alta o actualizar endpoints de agencias compatibles con el esquema estándar (tiempo operativo estimado **$< 15\text{ minutos}$** vía actualización del *Registro*). Si una agencia exige un formato propietario inédito, el cambio queda aislado en un único *Adaptador de Salida* sin impactar las operaciones CRUD. | Requiere validación estricta de esquemas en el *Registro de Agencias* para evitar errores de configuración en caliente (*runtime*). |
| **RF-06** *(Integración con Agencia Preferida)* | **Conseguido** | *Encapsulate* (Adaptadores de Salida), *Split Module* | El flujo completo de derivación (consulta al registro en caché $\le 2\text{ ms}$ + traducción del itinerario $\le 10\text{ ms}$ + envío POST HTTPS saliente) se ejecuta de forma aislada del flujo de lectura principal, permitiendo transmitir el **100% de los datos consolidados del viaje** a la agencia elegida por el usuario. | La confirmación final queda sujeta a la disponibilidad de la API receptora de la agencia externa. |

### Revisión del Objetivo y Decisión de Continuidad

| Dimensión | Evaluación |
| :--- | :--- |
| **Logro del objetivo de la iteración** | **Conseguido.** Se integró la derivación hacia agencias de viaje garantizando crecimiento comercial y alta de nuevos convenios sin fricción ni acoplamiento sobre el núcleo del sistema. |
| **Evaluación del propósito de diseño** | **Arquitectura completa y estable.** Tras 4 iteraciones, el diseño satisface todos los impulsores arquitectónicos primarios (Atributos de Calidad, Restricciones, Preocupaciones y Requerimientos Funcionales) mediante tácticas y patrones estandarizados. |
| **Decisión de continuidad** | **Continuar iterando**. Se avanzará hacia la Iteración 5 para integrar el *Servicio de Asistente Virtual* como soporte interactivo de primer nivel conectado al *Servicio Central* y al *Enrutador de Agencias*. |

### Trazabilidad Final de Requerimientos Funcionales Primarios

| ID | Requerimiento Funcional | Resolución Arquitectónica (Módulo / Iteración) |
| :--- | :--- | :--- |
| **RF-01** | Procesamiento de Correo | Resuelto en la **Iteración 2**. Responsabilidad asignada al *Submódulo Extractor de Entidades (Parser)*, el cual escanea y extrae los datos utilizando los tokens de OAuth 2.0. |
| **RF-02** | Filtros y Whitelists | Resuelto en la **Iteración 2**. Responsabilidad encapsulada dentro del *Servicio de Ingesta de Correos*, que descarta mensajes no deseados antes de publicarlos en el Bus de Eventos. |
| **RF-03** | Integración con Terceros | Resuelto en la **Iteración 2**. Satisfecho mediante la instanciación de los *Adaptadores de APIs (Intermediarios)* que unifican los formatos de aerolíneas y hoteles. |
| **RF-04** | Gestión Manual | Resuelto en la **Iteración 1 y 4**. El *API Gateway* expone los endpoints estándar para que los usuarios realicen operaciones CRUD directamente sobre el *Submódulo Core de Itinerarios*. |
| **RF-05** | Ciclo de Vida del Viaje | Resuelto en la **Iteración 1 y 3**. El *Servicio Central de Itinerarios* maneja el agrupamiento lógico, y la *Base de Datos Transaccional* actualiza el estado (archivado) basándose en las fechas del viaje. |
| **RF-06** | Resolución de Problemas (Agencias) | Resuelto en la **Iteración 4** como impulsor principal. Satisfecho mediante el *Enrutador de Agencias*, el *Registro Dinámico* y los *Adaptadores de Salida*. |
| **RF-07** | Analítica de Datos | Resuelto en la **Iteración 3**. La responsabilidad de ejecutar consultas analíticas masivas fue derivada al *Almacén de Analítica (OLAP)* para no penalizar el sistema transaccional. |