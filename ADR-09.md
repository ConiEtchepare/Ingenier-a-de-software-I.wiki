## ADR-09: Encapsulamiento de Contratos de Agencias mediante Adaptadores de Salida Desacoplados

### Estado
Aceptado.

### Contexto y Problema
Al derivar un itinerario completo hacia una agencia de viajes asociada (RF-06), cada operador externo puede exigir formatos de mensaje, estructuras JSON/XML o reglas de mapeo particulares. Es necesario resolver QA-06 y RF-06 garantizando que las particularidades de integración de cada agencia queden encapsuladas sin contaminar el modelo canónico interno de Trotamundos.

### Suposiciones
* El modelo canónico de itinerario consolidado en el Servicio Central contiene todos los campos requeridos por las agencias asociadas (datos del pasajero, tramos, códigos PNR y reservas).

### Alternativas Consideradas

1. **Transformación Directa en el Enrutador o Core:** Incluir bloques condicionales (`if/switch` por agencia) dentro del enrutador para armar el payload de cada proveedor.
   * *Pros:* Evita crear clases o submódulos adaptadores separados inicialmente.
   * *Contras:* Viola el principio de encapsulamiento (QA-06); el componente crece de forma monolítica con cada convenio y un cambio en el esquema de una agencia obliga a tocar la lógica compartida de enrutamiento.

2. **Imposición de un Webhook Único Estándar a Todas las Agencias:** Exigir que todas las agencias externas implementen un endpoint receptor idéntico definido por Trotamundos.
   * *Pros:* Elimina por completo la necesidad de traducir payloads salientes.
   * *Contras:* Dificulta la adopción comercial (RF-06) con agencias consolidadas o sistemas GDS heredados que no modifican sus APIs receptoras.

3. **Adaptadores de Salida Encapsulados (Patrón Adapter):** Instanciar adaptadores independientes por familia de contrato o agencia que traducen el modelo canónico interno al formato específico esperado por cada API externa.
   * *Pros:* Encapsula al 100% los cambios de formato externo (QA-06); permite integrar tanto agencias modernas como sistemas con esquemas propietarios (RF-06); facilita pruebas unitarias y de contrato aisladas por agencia.
   * *Contras:* Requiere desarrollar un nuevo adaptador específico únicamente cuando se incorpora una agencia cuyo contrato no coincide con ninguno de los adaptadores existentes.

### Decisión
Implementaremos **Adaptadores de Salida Encapsulados (Opción 3)** invocables dinámicamente por el *Enrutador de Agencias*.

### Justificación
Se descarta la transformación condicional compartida por generar acoplamiento creciente, y el webhook único rígido por limitar acuerdos comerciales. Los *Adaptadores de Salida* completan el desacoplamiento bidireccional de la arquitectura de Trotamundos.