# Iteración 2: Refinamiento de Integraciones Externas y Seguridad

En esta segunda iteración, el diseño realiza una descomposición sobre los componentes periféricos de integración definidos en la Iteración 1. El objetivo principal es resolver de manera táctica los mecanismos de delegación de autorización segura para el acceso a las casillas de correo de los usuarios, así como la estandarización e interoperabilidad de las estructuras de datos heterogéneas provenientes de múltiples APIs de terceros.

## Paso 2: Establecimiento del Objetivo de la Iteración 
* **Objetivo de la iteración:** Diseñar el mecanismo seguro de autorización y estandarización de datos para la integración con servicios de terceros. 
* **Impulsores seleccionados:**
  * **QA-05 y CON-02:** Validar credenciales y garantizar el acceso delegado a los correos sin comprometer las contraseñas reales.
  * **QA-04:** Consumir e interpretar datos provenientes de múltiples APIs propietarias exponiendo un modelo de datos unificado.

## Paso 3: Selección de los Elementos del Sistema a Refinar
De la arquitectura base definida en la Iteración 1, seleccionamos los siguientes componentes para refinarlos internamente:   
* Servicio de Ingesta de Correos.
* Conectores de Proveedores de Viajes.

## Paso 4: Identificación y Selección de los Conceptos de Diseño

Para resolver los impulsores seleccionados (QA-05, CON-02 y QA-04), se comparan tres alternativas técnicas antes de seleccionar los patrones y tácticas definitivas:

### Evaluación y Comparación de Alternativas Arquitectónicas

| Criterio / Driver | Alternativa 1: Credenciales IMAP + Parseo Directo en Core | Alternativa 2: Reenvío Manual de Correos + ESB Centralizado | Alternativa 3: OAuth 2.0 (Scopes Mínimos) + Capa Anticorrupción (Adaptadores) |
| :--- | :--- | :--- | :--- |
| **Descripción** | Almacenar contraseñas cifradas para leer vía IMAP y mapear las respuestas de aerolíneas directamente en el *Core*. | Pedir al usuario que reenvíe sus reservas a una casilla `@trotamundos` y usar un bus empresarial (ESB) para transformar datos. | Delegación vía OAuth 2.0 con bóveda de tokens + submódulos adaptadores independientes por proveedor (*Anti-Corruption Layer*). |
| **Seguridad y Privacidad (`QA-05`, `CON-02`)** | **Crítica (Incumple):** Almacenar contraseñas otorga acceso total a la casilla personal y compromete las credenciales reales. | **Alta:** No requiere acceso a la casilla del usuario, pero depende de reglas manuales propensas a error. | **Óptima:** Acceso sin contraseñas mediante *Access/Refresh Tokens* de solo lectura cifrados y revocables. |
| **Interoperabilidad (`QA-04`)** | **Baja:** Un cambio en el JSON/XML de una aerolínea obliga a modificar y redesplegar el *Core*. | **Media:** El ESB centraliza transformaciones, pero introduce un cuello de botella y acoplamiento central. | **Óptima:** Cada adaptador traduce al modelo canónico de eventos, aislando por completo los formatos propietarios. |
| **Automatización (`RF-01`)** | **Automática:** Lectura en segundo plano sin intervención constante. | **Manual / Fricción:** Falla si el usuario olvida reenviar un correo de cambio de puerta o cancelación. | **Automática:** Detección continua en segundo plano tras un único consentimiento inicial. |

### Tácticas de Atributos de Calidad Seleccionadas

Sobre la alternativa seleccionada, se instancian las siguientes tacticas: 

* **Tácticas de Seguridad (QA-05 y CON-02):**
  * *Authorize Access:* Uso del estándar OAuth 2.0. El sistema obtiene un Token de Acceso delegado para leer correos sin conocer ni almacenar la contraseña del usuario.
  * *Limit Access:* El alcance (*scope*) del token se restringe estrictamente a solo lectura y únicamente el Gestor de Autorización tiene acceso a las claves de desencriptación.
* **Tácticas de Interoperabilidad (QA-04):**
  * *Use an Intermediary:* Implementación de conectores dedicados que traducen los formatos propietarios de cada aerolínea y hotel (XML, JSON) al esquema de eventos estandarizado de Trotamundos.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Delegación OAuth 2.0 con scopes mínimos + Capa Anticorrupción mediante Adaptadores)**, descartando el almacenamiento de credenciales IMAP por violar CON-02 y QA-05, y descartando el reenvío manual por comprometer la captura automática de reservas. El análisis completo de alternativas, pros, contras y trade-offs se documenta en [ADR-03](ADR-03) y [ADR-04](ADR-04).

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades
- **Gestor de Autorización:** Responsable del flujo de consentimiento OAuth 2.0, almacenamiento cifrado y rotación/refresco automático de tokens de acceso.
- **Extractor de Entidades:** Submódulo stateless que solicita un token vigente al Gestor de Autorización para leer correos y extraer datos de viaje (PNR, vuelos, hoteles).
- **Adaptadores de APIs:** Componentes que actúan como intermediarios (Use an Intermediary) traduciendo las respuestas propietarias de los proveedores de viajes al esquema canónico interno.

### Definición de Interfaces y Contratos
- **Gestor OAuth <-> Extractor:** Interfaz interna segura en memoria donde el Gestor provee el Access Token válido de corta duración para que el Extractor pueda operar.
- **Extractor / Adaptadores <-> APIs de Terceros:** Conexiones HTTP/HTTPS salientes. El Extractor utiliza llamadas gobernadas estrictamente por OAuth 2.0, y los Adaptadores utilizan las credenciales (API Keys) de cada proveedor de viajes.
- **Extractor / Adaptadores <-> Bus de Eventos:** Interfaz asíncrona donde los componentes publican mensajes con el formato estandarizado hacia el Message Broker.

## Paso 6: Dibujo de Vistas y Documentación de Decisiones de Diseño

Para esta segunda iteración, capturamos las representaciones visuales del refinamiento realizado sobre los componentes de integración, ilustrando tanto la estructura estática como el comportamiento en tiempo de ejecución.

### Vista de Módulos

```mermaid
flowchart TD
    CapaIntegracion["Capa de Integración Externa (Nivel 1)"]
    
    CapaIntegracion --> ModIngesta["Módulo de Ingesta de Correo (Nivel 2)"]
    CapaIntegracion --> ModConectores["Módulo de Conectores de Proveedores (Nivel 2)"]

    ModIngesta --> SubOAuth["Submódulo Gestor de Autorización (OAuth)"]
    ModIngesta --> SubParser["Submódulo Extractor de Entidades"]

    ModConectores --> SubAerolineas["Submódulo Adaptador de Aerolíneas (Intermediario)"]
    ModConectores --> SubHoteles["Submódulo Adaptador de Hoteles (Intermediario)"]

    classDef l1 fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef l2 fill:#e2e8f0,stroke:#64748b,color:#0f172a,font-weight:bold;
    classDef sub fill:#f8fafc,stroke:#3b82f6,color:#0f172a;

    class CapaIntegracion l1;
    class ModIngesta,ModConectores l2;
    class SubOAuth,SubParser,SubAerolineas,SubHoteles sub;
```

#### Leyenda – Vista de Módulos:
- Caja oscura: Capa de integración externa definida en la Iteración 1.
- Cajas grises: Módulos principales seleccionados para refinamiento en esta iteración.
- Cajas blancas con borde azul: Submódulos internos especializados con responsabilidades aisladas.
- Flecha: Relación estructural es parte de (descomposición estática).



### Vista de Componentes y Conectores

```mermaid
flowchart TD
    subgraph Ingesta ["Servicio de Ingesta de Correos"]
        OAuthMgr["Instancia: Gestor OAuth"]
        Parser["Instancia: Extractor de Entidades"]
        
        OAuthMgr -- "Inyección de Token (Sincrónico)" --> Parser
    end

    subgraph Conectores ["Conectores de Proveedores"]
        Adapter["Instancias: Adaptadores de APIs"]
    end
    
    EventBus(("Bus de Eventos"))

    %% Flujos de publicación asincrónica
    Parser -. "Mensaje asincrónico: Reserva Extraída" .-> EventBus
    Adapter -. "Mensaje asincrónico: Estado Traducido" .-> EventBus

    %% Conexiones Externas (Protocolos)
    Parser <-->|"Lectura HTTP/REST (Autorización: OAuth 2.0)"| Gmail["APIs de Correo (Gmail/Outlook)"]
    Adapter <-->|"Llamadas HTTP/REST (Formatos Propietarios)"| APIsExt["APIs de Aerolíneas/Hoteles"]

    classDef sec fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef comp fill:#f1f5f9,stroke:#475569,color:#0f172a;
    classDef broker fill:#dcfce7,stroke:#16a34a,color:#14532d,font-weight:bold;
    classDef ext fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;

    class OAuthMgr sec;
    class Parser,Adapter comp;
    class EventBus broker;
    class Gmail,APIsExt ext;
```
#### Leyenda – Vista de Componentes y Conectores:
- Componente amarillo (Gestor OAuth): Componente crítico de seguridad encargado de custodiar y rotar credenciales delegadas.
- Componentes grises: Instancias de procesamiento stateless (extractores y adaptadores anticorrupción).
- Nodo circular verde (Bus de Eventos): Message Broker que recibe exclusivamente eventos normalizados al modelo canónico.
- Componentes rojos: Plataformas externas de correo y proveedores turísticos.
- Flecha: Comunicación sincrónica (inyección de token o llamadas HTTPS salientes).
- Flecha punteada: Publicación asíncrona de mensajes estandarizados hacia el broker.

### Registro de Decisiones de Diseño
Las resoluciones clave de esta iteración se registran formalmente de forma separada por decisión:
- [ADR-03](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-03): Implementación de Seguridad Delegada mediante OAuth 2.0 y Scopes Mínimos para Ingesta de Correos.
- [ADR-04](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-04): Implementación de Capa Anticorrupción (Adaptadores) con Modelo Canónico para Integraciones Externas.

## Paso 7: Evaluación de Diseño

### Análisis del Diseño contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Tácticas Aplicadas | Estimación Cuantitativa y Justificación | Trade-offs y Riesgos Pendientes |
| :--- | :--- | :--- | :--- | :--- |
| **QA-05 y CON-02** *(Seguridad y Privacidad de Correo)* | **Conseguido** | *Authorize Access (OAuth 2.0)*, *Limit Access* | **0% de contraseñas almacenadas** en Trotamundos. Los *Access Tokens* poseen validez temporal acotada ($\le\$ 60 min) y *scopes* de solo lectura, mientras que los *Refresh Tokens* se almacenan cifrados (AES-256). La obtención interna del token añade $\le\$ 10 ms por lote de escaneo. | Requiere gestionar la revocación de permisos por parte del usuario y superar los procesos de verificación de seguridad de los proveedores de correo. |
| **QA-04** *(Interoperabilidad con APIs Propietarias)* | **Conseguido** | *Use an Intermediary (Anti-Corruption Layer)* | El **100%** de los eventos publicados en el *Bus de Eventos* respetan un único esquema canónico estandarizado, aislando al núcleo de los formatos heterogéneos (JSON/XML) de aerolíneas y hoteles. | Incrementa el esfuerzo inicial de desarrollo al requerir construir y mantener un adaptador específico por cada proveedor integrado. |

### Revisión del Objetivo y Decisión de Continuidad

| Dimensión | Evaluación |
| :--- | :--- |
| **Logro del objetivo de la iteración** | **Conseguido.** El diseño resuelve de manera táctica la interacción segura con casillas personales sin almacenar contraseñas y garantiza la estandarización de los datos entrantes. |
| **Evaluación del propósito de diseño** | **Arquitectura en progreso.** Quedan riesgos críticos relacionados con el tiempo de respuesta hacia el usuario final ($\le\$ 800 ms), la persistencia y la consolidación de datos. |
| **Decisión de continuidad** | **Continuar iterando (Iteración 3).** Se avanzará con la Iteración 3, enfocada en refinar el **Servicio Central de Itinerarios** para resolver la persistencia de datos, la performance de lectura (800 ms) y el aislamiento analítico. |