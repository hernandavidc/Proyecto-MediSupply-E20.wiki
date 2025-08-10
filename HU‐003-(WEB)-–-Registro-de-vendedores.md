| Identificador | HU-003 |
| --- | --- |
| Nombre | Registro de vendedores |
| Descripción | Como administrador quiero registrar y actualizar vendedores para organizar la fuerza comercial por país. |
| Criterios de aceptación | **Campos (formulario):**<br>- `nombre_completo` (texto, obligatorio)<br>- `email_corporativo` (email, obligatorio, único)<br>- `pais_asignado` (select: **Colombia, Perú, Ecuador, México**, obligatorio)<br>- `estado` (select: **activo, inactivo**, obligatorio)<br>**Validaciones:** email único; sin espacios vacíos.<br>**Reglas:** no permitir eliminar si tiene planes de venta asociados.<br>**SLA:** ≤ 2 segundos por operación.<br>**Auditoría:** altas/ediciones con usuario y fecha. |
| Fuente de datos | CRUD del sistema. |
| Mock | *Pendiente de diseño* |