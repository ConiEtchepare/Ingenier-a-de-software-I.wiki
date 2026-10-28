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