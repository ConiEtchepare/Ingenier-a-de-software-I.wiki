## ADR-03: Delegación de Autorización mediante OAuth 2.0 con Scopes Mínimos y Custodia Cifrada de Tokens

### Estado
Aceptado.

### Contexto y Problema
Para automatizar la detección de reservas de viaje (RF-01), "Trotamundos" necesita leer correos electrónicos de confirmación en las casillas personales de 15 millones de cuentas proyectadas. Al tratarse de información altamente sensible, la restricción CON-02 y el escenario QA-05 prohíben comprometer las credenciales de los usuarios y exigen restringir el acceso estrictamente a los mensajes relevantes.

### Suposiciones
* Los principales proveedores de correo soportan el estándar OAuth 2.0 Authorization Code.
* Los usuarios pueden revocar el acceso tanto desde el panel de Trotamundos como desde su proveedor de correo en cualquier momento.

### Alternativas Consideradas

1. **Almacenamiento de Credenciales IMAP:** Solicitar usuario y contraseña de correo, almacenarlos cifrados en base de datos y conectarse mediante protocolos IMAP/POP3.
   * *Pros:* Compatible con cualquier servidor de correo heredado sin depender de APIs REST modernas.
   * *Contras:* Viola directamente la restricción CON-02 y el atributo QA-05, otorga acceso irrestricto a toda la casilla privada del usuario y expone el sistema a brechas catastróficas ante una filtración de base de datos.

2. **Reenvío Manual de Correos a una Casilla Central:** El usuario configura reglas de reenvío o envía manualmente cada reserva.
   * *Pros:* Elimina la necesidad de gestionar tokens o permisos de acceso sobre las casillas personales.
   * *Contras:* Introduce alta fricción de usabilidad (QA-07) y provoca pérdida de actualizaciones críticas en tiempo real (cambios de puerta o cancelaciones) si el usuario olvida configurar o actualizar sus filtros.

3. **Delegación de Autorización OAuth 2.0 con Scopes Mínimos y Custodia Cifrada (KMS):** Flujo OAuth 2.0 Authorization Code con permisos de solo lectura, almacenando únicamente Refresh Tokens cifrados (AES-256) en un submódulo aislado (Gestor de Autorización).
   * *Pros:* 0% de contraseñas almacenadas, acceso revocable y acotado a solo lectura (QA-05, CON-02), experiencia fluida de un solo clic para el usuario (RF-01).
   * *Contras:* Requiere implementar lógica de rotación/refresco automático de tokens (overhead interno $\le\$ 10 ms) y superar auditorías de verificación de seguridad de los proveedores de correo.

### Decisión
Implementaremos **OAuth 2.0 con Scopes Mínimos y Custodia Cifrada (Opción 3)** centralizado en el submódulo Gestor de Autorización.

### Justificación
Se descarta la Opción 1 por incumplir las restricciones de seguridad y privacidad, y la Opción 2 por degradar la automatización y la experiencia de usuario. La Opción 3 cumple íntegramente QA-05 y CON-02, aislando los secretos criptográficos en un único submódulo con acceso controlado.