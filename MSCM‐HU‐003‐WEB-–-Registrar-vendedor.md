| Identificador | HU-003 |
| --- | --- |
| Nombre | Registro de vendedores |
| Descripción | Como administrador quiero registrar  vendedores para organizar la fuerza comercial por país. |
| Criterios de aceptación | **Campos (formulario):**<br>- `nombre_completo` (texto, obligatorio)<br>- `email_corporativo` (email, obligatorio, único)<br>- `pais_asignado` (select: **Colombia, Perú, Ecuador, México**, obligatorio)<br>- `estado` (select: **activo, inactivo**, obligatorio)<br>**Validaciones:** email único; sin espacios vacíos.<br>**Reglas:** no permitir eliminar si tiene planes de venta asociados.<br><br>**Auditoría:** altas/ediciones con usuario y fecha. |
| Fuente de datos | CRUD del sistema. |
| Mock | <img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/65df2cfc-25ec-4ddc-8f6c-dc980a4d89d6" />|
| Puntos de historia | 5 |
| Valor de negocio | 5 |
| Responsable |  |

## Revisión

| Atributo                | Comentario | Realizado por |
| ----------------------- | ---------- | ------------- |
| Independiente           | La historia de usuario no tiene dependencias. | Adrián Becerra |
| Negociable              | La historia de usuario esta sujeta a la negociación. | Adrián Becerra |
| Valiosa                 | La historia de usuario agrega valor al negocio. | Adrián Becerra |
| Estimable               | La historia de usuario tiene un alcance que se puede estimar. | Adrián Becerra |
| Suficientemente pequeña | La historia de usuario tiene un alcance concreto y no es grande. | Adrián Becerra |
| Testeable               | La historia de usuario se puede probar. | Adrián Becerra |

## Observaciones adicionales

| Atributo    | Comentario | Realizado por |
| ----------- | ---------- | ------------- |
| Completo    | El nombre debe representar una acción (Ej.: Registrar vendedores) | Adrián Becerra |
|             | La enunciado de la historia se puede mejorar porque ya que el titulo habla de registrar vendedores, deberíamos dejar de lado la definición de que podemos actualizar también. U otra opción podría ser dividir la historia de usuario en registro y actualización. | Adrián Becerra |
|             | Se podría manejar los SLA como requisitos de calidad | Adrián Becerra |