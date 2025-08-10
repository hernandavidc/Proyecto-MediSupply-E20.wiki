| Identificador | HU-003 |
| --- | --- |
| Nombre | Registro de vendedores |
| Descripción | Como administrador quiero registrar y actualizar vendedores para organizar la fuerza comercial por país. |
| Criterios de aceptación | **Campos (formulario):**<br>- `nombre_completo` (texto, obligatorio)<br>- `email_corporativo` (email, obligatorio, único)<br>- `pais_asignado` (select: **Colombia, Perú, Ecuador, México**, obligatorio)<br>- `estado` (select: **activo, inactivo**, obligatorio)<br>**Validaciones:** email único; sin espacios vacíos.<br>**Reglas:** no permitir eliminar si tiene planes de venta asociados.<br>**SLA:** ≤ 2 segundos por operación.<br>**Auditoría:** altas/ediciones con usuario y fecha. |
| Fuente de datos | CRUD del sistema. |
| Mock | <img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/65df2cfc-25ec-4ddc-8f6c-dc980a4d89d6" />|