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

### Tácticas de Atributos de Calidad

A. Tácticas de Seguridad

* **Authorize Access:** Uso del estándar OAuth 2.0. El sistema obtendrá un Token de Acceso para leer correos sin conocer la contraseña del usuario.
* **Limit Access:** El alcance del token será estrictamente de lectura y solo el Servicio de Ingesta tendrá acceso a las claves de desencriptación.

B. Tácticas de Interoperabilidad 
* **Use an Intermediary:** Implementación de conectores dedicados que traducen los formatos propietarios de cada aerolínea (XML, JSON) al esquema de eventos estandarizado de Trotamundos.

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades
* **Gestor de Autorización:** Responsable del flujo de consentimiento, almacenamiento seguro y rotación/refresco automático de tokens de acceso.
* **Extractor de Entidades:** Submódulo que utiliza el token válido para leer correos y extraer datos de viaje (PNR, vuelos, hoteles).
* **Adaptadores de APIs:** Componentes que actúan como intermediarios (Use an Intermediary) traduciendo las respuestas de los proveedores de viajes al esquema interno.

### Definición de Interfaces
* Gestor OAuth <-> Extractor: Interfaz en memoria donde el Gestor provee el Token de Acceso válido para que el Extractor pueda operar.
* Extractor / Adaptadores <-> APIs de Terceros: Conexiones HTTP salientes. El Extractor utiliza llamadas gobernadas estrictamente por OAuth 2.0, y los Adaptadores utilizan las credenciales (API Keys) de cada proveedor de viajes.
* Extractor / Adaptadores <-> Bus de Eventos: Interfaz asincrónica donde los componentes publican mensajes con el formato estandarizado hacia el Message Broker

## Paso 6: Dibujo de Vistas y Documentación de Decisiones de Diseño 

Para esta segunda iteración, capturamos las representaciones visuales del refinamiento realizado sobre los componentes de integración. Al igual que en la iteración anterior, se esbozan dos vistas complementarias para ilustrar tanto la estructura estática como el comportamiento en tiempo de ejecución.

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
```

### Vista de Componentes y Conectores
```mermaid
flowchart TD
    subgraph "Servicio de Ingesta de Correos"
        OAuthMgr["Instancia: Gestor OAuth"]
        Parser["Instancia: Extractor de Entidades"]
        
        OAuthMgr -- "Inyección de Token" --> Parser
    end

    subgraph "Conectores de Proveedores"
        Adapter["Instancias: Adaptadores de APIs"]
    end
    
    EventBus(("Bus de Eventos"))

    %% Flujos de publicación asincrónica
    Parser -- "Mensaje asincrónico: Reserva Extraída" --> EventBus
    Adapter -- "Mensaje asincrónico: Estado Traducido" --> EventBus

    %% Conexiones Externas (Protocolos)
    Parser <-->|"Lectura HTTP/REST (Autorización: OAuth 2.0)"| Gmail["APIs de Correo (Gmail/Outlook)"]
    Adapter <-->|"Llamadas HTTP/REST (Formatos Propietarios)"| APIsExt["APIs de Aerolíneas/Hoteles"]
```
### Registro de Decisiones de Diseño
Las resoluciones clave de esta iteración, que mitigan los riesgos de privacidad, se registran formalmente:
* **ADR-02:**  Implementación de Seguridad Delegada (OAuth 2.0) y Capa Anticorrupción (Adaptadores) para integraciones externas.

## Paso 7: Evaluación de Diseño

### Análisis del Diseño contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Justificación Arquitectónica y Tácticas |
| :--- | :--- | :--- |
| **CON-02 y QA-05** | Conseguido | La arquitectura integra un Gestor de Autorización que implementa OAuth 2.0 y restringe el alcance, permitiendo la lectura de datos sin solicitar ni almacenar las contraseñas de los usuarios. |
| **QA-04** | Conseguido | La implementación de Conectores dedicados actúa como una capa anticorrupción, traduciendo los contratos de datos heterogéneos de múltiples APIs (aerolíneas, hoteles) al formato estándar de eventos de Trotamundos. |

### Revisión del Objetivo de la Iteración y Propósito del Diseño
* **Logro del objetivo de la iteración:** El diseño parcial resuelve de manera táctica la interacción segura con proveedores externos y garantiza la estandarización de los datos entrantes.
* **Evaluación del propósito de diseño:** Quedan riesgos críticos relacionados con el tiempo de respuesta hacia el usuario final, la internacionalización y la consolidación de los datos.
* **Decisión de continuidad:** Es necesario iterar. Se avanzará con la Iteración 3, enfocada en refinar el "Servicio Central de Itinerarios" para resolver la persistencia de datos, la performance de lectura (800 ms) y el aislamiento analítico.
