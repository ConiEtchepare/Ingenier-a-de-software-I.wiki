# Iteración 3: Lectura, Presentación y Aislamiento Analítico

En esta tercera iteración, el diseño hace un "zoom" sobre el núcleo del sistema ("Servicio Central de Itinerarios") y su capa de persistencia de datos. El objetivo es resolver de forma táctica la latencia de cara al usuario final en las lecturas de itinerarios, la adaptación dinámica de la interfaz a diferentes idiomas y el aislamiento estricto de las cargas de trabajo analíticas pesadas para no impactar el rendimiento del sistema transaccional.

## Paso 2: Establecimiento del Objetivo de la Iteración
* Objetivo de la iteración: Diseñar la estrategia de persistencia, almacenamiento en caché y presentación del Servicio Central de Itinerarios para garantizar respuestas de lectura ultrarrápidas, soporte multi-idioma dinámico y aislamiento estricto de las cargas de trabajo analíticas.
* Impulsores seleccionados:
    * QA-01: Garantizar un tiempo de respuesta de lectura de itinerarios menor a 800 ms y un First Contentful Paint (FCP) de 1,4 segundos al cargar la interfaz.
    * QA-07: Internacionalización. Soporte dinámico para presentar contenido y etiquetas en múltiples idiomas sin alterar la lógica de negocio.
    * CRN-05: Aislamiento de la analítica pesada. Las consultas de reportes masivos no deben penalizar la base de datos transaccional ni aumentar la latencia del usuario final.

## Paso 3: Selección de los Elementos del Sistema a Refinar
De la arquitectura base definida en la Iteración 1, seleccionamos los siguientes elementos para descomponerlos e instanciarlos en Nivel 2:
* Servicio Central de Itinerarios
* Capa de Persistencia y Datos (Base de Datos)

## Paso 4: Identificación y Selección de los Conceptos de Diseño

Para resolver los impulsores seleccionados (QA-01, QA-07 y CRN-05), se evalúan alternativas arquitectónicas por cada dimensión antes de instanciar las tácticas definitivas:

### Evaluación y Comparación de Alternativas Arquitectónicas

| Criterio / Driver | Alternativa 1: Lectura Directa en BD Única + i18n en Backend | Alternativa 2: Réplicas de Lectura SQL + Traducción SSR por Petición | Alternativa 3: Caché Distribuida (Cache-Aside) + CDN + Almacén OLAP Separado |
| :--- | :--- | :--- | :--- |
| **Descripción** | Consultar siempre la base transaccional única, servir estáticos desde el servidor y traducir etiquetas en el backend. | Agregar réplicas de lectura relacionales para consultas/reportes y renderizar idiomas en el servidor por petición. | Capa de caché en memoria (*Cache-Aside*) + CDN para activos/JSON i18n + separación física OLTP/OLAP asíncrona. |
| **Performance y FCP (`QA-01`)** | **Insuficiente:** Consultas con múltiples *joins* en picos superan los $800\text{ ms}$ y servir estáticos desde origen penaliza el FCP ($> 2\text{ s}$). | **Moderada:** Mejora lecturas SQL, pero el renderizado dinámico por idioma añade carga de CPU en cada petición. | **Óptima:** Lecturas en caché en $< 5\text{ ms}$ (total $\le 250\text{ ms} < 800\text{ ms}$) y estáticos en borde CDN ($\text{FCP} \le 1,1\text{ s} < 1,4\text{ s}$). |
| **Usabilidad e Internacionalización (`QA-07`)** | **Acoplada:** Cambiar o agregar un idioma requiere modificar plantillas o redesplegar el backend. | **Funcional pero costosa:** Aumenta el tamaño de respuesta y exige invalidar caché por cada combinación usuario-idioma. | **Óptima:** Diccionarios JSON estáticos servidos desde CDN y resueltos en el cliente sin tocar el backend ni la caché de datos. |
| **Aislamiento Analítico (`CRN-05`)** | **Crítica (Incumple):** Las consultas analíticas pesadas bloquean índices y saturan I/O de la BD transaccional. | **Parcial:** Una réplica SQL comparte el mismo motor y esquema relacional, sufriendo contención ante agregaciones masivas. | **Óptima:** Motor OLAP separado alimentado asíncronamente; **0% de impacto** en CPU/I/O sobre la base OLTP. |

### Tácticas de Atributos de Calidad Seleccionadas

* **Tácticas de Performance (QA-01):**
  * *Maintain Multiple Copies of Data:* Implementación de una capa de Caché en Memoria (*Cache-Aside*) para almacenar los itinerarios activos leídos con frecuencia, reduciendo el acceso a disco y garantizando respuestas $\le\$ 800ms.
  * *Reduce Computational Overhead:* Distribución de activos estáticos de interfaz y diccionarios de traducción a través de una Red de Distribución de Contenido (CDN) cercana al usuario final, acelerando el FCP a $\le\$ 1,4 s.
* **Tácticas para el Aislamiento Analítico (Performance y Disponibilidad):**
  * *Maintain Multiple Copies of Data:* Uso de un Almacén Analítico (OLAP) separado físicamente de la base de datos transaccional (OLTP), alimentado de forma asíncrona para evitar bloqueos y contención de recursos.
* **Tácticas de Modificabilidad (QA-07):**
  * *Parameterize Data:* Desacople de las cadenas de texto del código fuente mediante diccionarios de internacionalización (archivos JSON/i18n) cargados dinámicamente según la configuración regional del usuario.

### Decisión de Diseño

Se selecciona la **Alternativa 3 (Caché en Memoria + CDN para activos/i18n + Separación física OLTP/OLAP)**, descartando las alternativas 1 y 2 por no garantizar el aislamiento estricto de cargas analíticas (CRN-05) ni optimizar el FCP global sin sobrecargar el backend (QA-01, QA-07). El análisis detallado de cada decisión se documenta en [ADR-05](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-05), [ADR-06](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-06) y [ADR-07](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-07).

## Paso 5: Instanciación de los Conceptos de Diseño

### Instanciación y Asignación de Responsabilidades
* **Motor de Consultas de Itinerarios:** Submódulo dentro del Servicio Central responsable de recibir las peticiones de lectura, verificar la presencia de datos en la caché y armar la respuesta optimizada para el cliente.
* **Caché en Memoria:** Componente de almacenamiento clave-valor de alta velocidad que guarda los itinerarios activos de los usuarios.
* **Base de Datos Transaccional:** Almacén principal que garantiza la consistencia de los datos del itinerario.
* **Almacén de Analítica:** Base de datos optimizada para lecturas pesadas y agregaciones, alimentada de forma asincrónica desde la base de datos transaccional.
* **Gestor de Internacionalización:** Componente cliente/servidor encargado de inyectar las traducciones correspondientes desde la CDN según la configuración regional.

### Definición de Interfaces
* Cliente <-> CDN: Interfaz HTTP/HTTPS para la descarga de recursos estáticos y archivos de traducción i18n.
* Motor de Consultas <-> Caché en Memoria: Interfaz en memoria de muy baja latencia mediante protocolo binario/TCP.
* Motor de Consultas <-> Base de Datos Transaccional: Consultas de lectura directa vía SQL/NoSQL únicamente cuando ocurre un fallo de caché.
* Base de Datos Transaccional <-> Almacén de Analítica: Mecanismo de replicación asincrónica para no impactar las escrituras transaccionales.

## Paso 6: Dibujo de Vistas y Documentación de Decisiones de Diseño

### Vista de Módulos 

```mermaid
flowchart TD
    ServicioCentral["Servicio Central de Itinerarios (Nivel 1)"]
    
    ServicioCentral --> ModConsultas["Módulo Motor de Consultas (Lectura)"]
    ServicioCentral --> ModPersistencia["Módulo de Persistencia y Caché"]
    ServicioCentral --> ModI18n["Módulo Gestor de Internacionalización (i18n)"]

    ModPersistencia --> SubCache["Submódulo Caché en Memoria"]
    ModPersistencia --> SubOLTP["Submódulo Almacén Transaccional (OLTP)"]
    ModPersistencia --> SubOLAP["Submódulo Almacén Analítico (OLAP)"]

    classDef l1 fill:#1e293b,stroke:#0f172a,color:#fff,font-weight:bold;
    classDef l2 fill:#e2e8f0,stroke:#64748b,color:#0f172a,font-weight:bold;
    classDef sub fill:#f8fafc,stroke:#3b82f6,color:#0f172a;

    class ServicioCentral l1;
    class ModConsultas,ModPersistencia,ModI18n l2;
    class SubCache,SubOLTP,SubOLAP sub;
```

#### Leyenda – Vista de Módulos:
- Caja oscura: Componente central definido en la Iteración 1.
- Cajas grises: Módulos funcionales descompuestos en esta iteración.
- Cajas blancas con borde azul: Submódulos especializados de almacenamiento y acceso a datos.
- Flecha: Relación estructural es parte de (descomposición jerárquica).

### Vista de Componentes y Conectores

```mermaid
flowchart TD
    Cliente["Cliente Web / Móvil"]
    
    subgraph Dist ["Distribución Estática (Borde)"]
        CDN["Red de Distribución de Contenido (CDN)"]
    end

    subgraph Core ["Servicio Central de Itinerarios"]
        MotorLectura["Motor de Consultas<br/>(Cache-Aside)"]
        GestorI18n["Gestor i18n"]
    end

    subgraph Datos ["Capa de Datos"]
        CacheMemoria[("Caché en Memoria<br/>(Clave-Valor)")]
        BDTransaccional[("Base de Datos Principal<br/>(OLTP)")]
        BDAnalitica[("Almacén Analítico<br/>(OLAP)")]
    end

    %% Relaciones de Tiempo de Ejecución
    Cliente <-->|"1. Carga interfaz y diccionarios JSON (HTTPS)"| CDN
    Cliente <-->|"2. Petición de itinerario (HTTPS / REST)"| MotorLectura
    
    MotorLectura <-->|"3. Consulta rápida (TCP Binario < 5 ms)"| CacheMemoria
    MotorLectura <-->|"4. Cache-Miss / Escritura (SQL)"| BDTransaccional
    
    BDTransaccional -. "5. Replicación / CDC Asíncrona" .-> BDAnalitica
    GestorI18n <-->|"Resolución de etiquetas"| Cliente

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef cdn fill:#fef3c7,stroke:#d97706,color:#78350f,font-weight:bold;
    classDef service fill:#f1f5f9,stroke:#475569,color:#0f172a;
    classDef db fill:#dcfce7,stroke:#16a34a,color:#14532d;

    class Cliente client;
    class CDN cdn;
    class MotorLectura,GestorI18n service;
    class CacheMemoria,BDTransaccional,BDAnalitica db;
```

#### Leyenda – Vista de Componentes y Conectores:

- Componente azul: Aplicaciones cliente (Web y Móvil).
- Componente amarillo (CDN): Red distribuida en borde para entrega estática de activos y diccionarios i18n.
- Componentes grises: Componentes lógicos de consulta y gestión de internacionalización.
- Cilindros verdes: Almacenes de datos especializados (Caché en memoria, BD transaccional OLTP y almacén analítico OLAP).
- Flecha: Comunicación sincrónica petición-respuesta.
- Flecha punteada: Replicación asíncrona de datos hacia el entorno analítico.

### Registro de Decisiones de Diseño
Las resoluciones arquitectónicas de esta iteración se registran de forma independiente por decisión bajo formato MADR:
- [ADR-05](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-05): Estrategia de Caché en Memoria (Cache-Aside) y CDN para Optimización de Lectura y FCP.
- [ADR-06](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-06): Separación Física de Cargas OLTP y OLAP mediante Replicación Asíncrona.
- [ADR-07](https://github.com/ConiEtchepare/Ingenier-a-de-software-I/wiki/ADR-07): Internacionalización Dinámica (i18n) Desacoplada mediante Diccionarios JSON en CDN.

## Paso 7: Evaluación de Diseño

### Análisis de Diseño contra los Impulsores Seleccionados

| Impulsor Seleccionado | Estado | Tácticas Aplicadas | Estimación Cuantitativa y Justificación | Trade-offs y Riesgos Pendientes |
| :--- | :--- | :--- | :--- | :--- |
| **QA-01** *(Performance)* | **Conseguido** | *Maintain Multiple Copies of Data* (Caché), *Reduce Computational Overhead* (CDN) | **Presupuesto de lectura ($\le 800\text{ ms}$):** Con una tasa esperada de *cache-hit* $\ge 85\%$, el flujo total suma: Red cliente-Gateway ($\approx 80\text{ ms}$) + Gateway ($\le 15\text{ ms}$) + Motor + Caché en memoria ($\le 10\text{ ms}$) + serialización ($\le 20\text{ ms}$) = **$\approx 125\text{ ms}$** (y $\approx 280\text{ ms}$ en *cache-miss* SQL), muy por debajo del límite de $800\text{ ms}$. **FCP:** La entrega estática desde nodos CDN cercanos reduce el FCP a **$\le 1,1\text{ s}$** ($< 1,4\text{ s}$). | Introduce complejidad de invalidación de caché ante actualizaciones de reservas; un *cache-miss* simultáneo masivo requiere protección con TTL escalonado. |
| **QA-07** *(Usabilidad e Internacionalización)* | **Conseguido** | *Parameterize Data* (Diccionarios JSON en CDN) | El **100%** de las etiquetas de interfaz se externalizan en archivos `locales/{lang}.json` ($\approx 30\text{–}50\text{ KB}$ comprimidos con Brotli, descarga $\le 40\text{ ms}$ desde CDN). Agregar o corregir un idioma requiere **0 redespliegues** del backend y mantiene intacta la caché de itinerarios. | No traduce automáticamente contenido libre generado por terceros (ej. textos internos de correos originales), solo la interfaz y estados normalizados. |
| **CRN-05** *(Aislamiento de Analítica Pesada)* | **Conseguido** | *Maintain Multiple Copies of Data* (Separación OLTP / OLAP asíncrona) | Las consultas de agregación y reportes masivos ejecutan exclusivamente sobre el almacén OLAP separado, generando **0% de consumo de CPU, memoria o bloqueos I/O** sobre la base transaccional OLTP. | El almacén analítico opera con un desfase eventual respecto al estado transaccional en tiempo real (ventana de replicación de segundos/minutos), aceptable para analítica. |

### Revisión del Objetivo y Decisión de Continuidad

| Dimensión | Evaluación |
| :--- | :--- |
| **Logro del objetivo de la iteración** | **Conseguido.** Las decisiones sobre la capa de datos y distribución estática satisfacen con holgura los presupuestos de latencia ($< 800\text{ ms}$ / FCP $1,4\text{ s}$), soporte multi-idioma sin acoplamiento y aislamiento analítico completo. |
| **Evaluación del propósito de diseño** | **Arquitectura en progreso.** Si bien el núcleo transaccional y de lectura está resuelto, aún falta refinar los mecanismos de evolucionabilidad/extensibilidad y las funcionalidades colaborativas y comerciales (compartir itinerarios y derivación a agencias). |
| **Decisión de continuidad** | **Continuar iterando (Iteración 4).** Se avanzará hacia la Iteración 4, enfocada en la Evolucionabilidad (QA-06), la funcionalidad de compartir itinerarios (RF-05) y la derivación a agencias de viaje (RF-06). |
