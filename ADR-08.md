## ADR-08: Separación Modular (Split Module) y Configuración en Tiempo de Ejecución para Alta de Agencias

### Estado
Aceptado.

### Contexto y Problema
El sistema "Trotamundos" debe permitir derivar itinerarios a la agencia de viajes preferida del usuario (RF-06) y facilitar la incorporación continua de nuevos convenios comerciales con impacto nulo o mínimo en el núcleo del sistema (QA-06). Si los endpoints, credenciales y reglas de enrutamiento de cada agencia se codifican dentro del módulo CRUD principal de itinerarios, cada alta o actualización comercial exigirá modificar código fuente y redesplegar un servicio crítico.

### Suposiciones
* Los parámetros operativos de cada agencia asociada (URL destino, estado activo, credenciales y tipo de adaptador) pueden representarse de forma declarativa en un recurso de configuración externa.

### Alternativas Consideradas

1. **Configuración Hardcodeada en el Código del Servicio Central:** Definir las URLs y lógica de selección de agencias mediante estructuras estáticas dentro del código del servicio de itinerarios.
   * *Pros:* Simplicidad inicial sin necesidad de gestionar archivos o almacenes de configuración externos.
   * *Contras:* Viola QA-06, cada nuevo convenio comercial o cambio de endpoint requiere modificar código, compilar y redesplegar todo el servicio.

2. **Variables de Entorno Estáticas por Despliegue:** Parametrizar cada agencia mediante variables de entorno del contenedor.
   * *Pros:* Separa los valores sensibles del código fuente.
   * *Contras:* Sigue exigiendo reiniciar o redesplegar las instancias del servicio cada vez que se agrega o modifica una agencia asociada.

3. **Separación Modular (Split Module) + Registro de Agencias en Tiempo de Ejecución (Runtime Binding):** Aislar la lógica de derivación en un submódulo *Enrutador de Agencias* que consulta dinámicamente un *Registro de Agencias* externo en tiempo de ejecución.
   * *Pros:* Permite dar de alta, pausar o actualizar endpoints de agencias en < 15 minutos sin tocar código ni redesplegar (QA-06); aísla el flujo de derivación del CRUD principal.
   * *Contras:* Introduce una dependencia de lectura en tiempo de ejecución hacia el Registro de Agencias (mitigada mediante caché local de configuración de corta duración < 2 ms y exige validar sintácticamente los cambios de configuración antes de publicarlos.

### Decisión
Implementaremos la **Separación Modular mediante el Enrutador de Agencias alimentado por un Registro de Agencias en Tiempo de Ejecución (Opción 3)**.

### Justificación
Se descartan las opciones 1 y 2 porque acoplan el crecimiento comercial del negocio a los ciclos de despliegue de software. La Opción 3 garantiza evolucionabilidad operativa inmediata (QA-06) manteniendo intacta la estabilidad del Core de itinerarios.