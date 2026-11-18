## ADR-02: Uso de API Gateway Único frente a Backend for Frontend (BFF)

### Estado
Aceptado.

### Contexto y Problema
El sistema "Trotamundos" debe ser consumido tanto desde una aplicación Web (tiempo de respuesta $\le\$ 800 ms) como desde una aplicación Móvil nativa. Es necesario definir cómo exponer los servicios internos a ambas plataformas garantizando seguridad (QA-05 — acceso autorizado con OAuth 2.0), reutilización de contratos (CON-03 — soporte multi-plataforma) y manteniendo el alcance acotado para el equipo de desarrollo.

### Suposiciones
* Ambas plataformas cliente (Web y Móvil) consumen los mismos recursos de dominio definidos en el contrato OpenAPI 3.0.
* El API Gateway se desplegará en clúster activo-activo detrás de un balanceador de carga para evitar puntos únicos de falla.

### Alternativas Consideradas

1. **Exposición Directa de Microservicios a los Clientes:** Cada cliente Web o Móvil se comunica directamente con los endpoints de cada microservicio interno.
   * *Pros:* Elimina saltos de red intermedios (ahorra $\approx 5\text{–}15\text{ ms}$ de latencia).
   * *Contras:* Expone la topología interna de red; obliga a duplicar autenticación, TLS y *rate-limiting* en cada servicio; el cliente móvil debe orquestar múltiples peticiones por pantalla, penalizando el presupuesto de $1,4\text{ s}$ de FCP (QA-01).

2. **Backend for Frontend (BFF) Dedicado por Plataforma:** Creación de un servicio de borde específico para la Web y otro independiente para la App Móvil.
   * *Pros:* Permite adaptar y recortar los *payloads* a medida de cada interfaz de usuario.
   * *Contras:* Duplica el código de borde, los pipelines y el mantenimiento para una mejora marginal de tamaño de respuesta, comprometiendo la gestión de tiempo y alcance del proyecto[cite: 1].

3. **API Gateway Único con Contratos Unificados (OpenAPI):** Un punto de entrada único desplegado en alta disponibilidad que centraliza seguridad, enrutamiento y limitación de tasa bajo un contrato estándar.
   * *Pros:* Centraliza autenticación OAuth 2.0 / JWT, TLS y *rate-limiting* en un solo componente (`QA-05`)[cite: 3]; mantiene un único contrato OpenAPI reutilizable por Web y Móvil (`CON-03`); habilita caché de respuestas en el borde para acelerar lecturas (`QA-01`).
   * *Contras:* Introduce un salto de red adicional ($\approx 5\text{–}15\text{ ms}$ por petición) y requiere redundancia activo-activo para no convertirse en un punto único de falla (`QA-02`)[cite: 3].

### Decisión
Implementaremos un **API Gateway Único (Opción 3)** desplegado en clúster activo-activo como fachada de entrada para Web y Móvil.

### Justificación
Se descarta la exposición directa por riesgos de seguridad y latencia por múltiples llamadas en móvil, y se descarta el esquema BFF para evitar duplicar mantenimiento sin necesidad real. El API Gateway único cumple con la restricción multi-plataforma (`CON-03`), respeta el enfoque *Spec-Driven Development*[cite: 2] y su impacto en latencia ($\le 15\text{ ms}$) es despreciable frente al margen de $800\text{ ms}$ exigido por `QA-01`[cite: 3].