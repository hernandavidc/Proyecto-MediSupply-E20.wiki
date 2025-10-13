| Identificador | HU-004 |
| --- | --- |
| Nombre | Creación de planes de venta |
| Descripción | Como administrador quiero crear planes de venta por vendedor, definiendo periodo, país y productos objetivo. |
| Criterios de aceptación | **Campos (formulario):**<br>- `vendedor_id` (select de vendedores activos, obligatorio)<br>- `periodo` (select: **Q1, Q2, Q3, Q4**, obligatorio)<br>- `anio` (entero 4 dígitos, obligatorio)<br>- `pais` (select: **Colombia, Perú, Ecuador, México**, obligatorio)<br>- `productos_objetivo[]` (multi-select desde catálogo, obligatorio)<br>- `meta_monetaria_usd` (decimal > 0, opcional)<br>**Validaciones:** combinación vendedor + periodo + año + país única; productos deben existir.<br>**Reglas:** no permitir eliminar si está en ejecución.<br><br>**Auditoría:** altas/ediciones con usuario y fecha. |
| Fuente de datos | CRUD del sistema; `vendedor_id` viene de HU-003 y `productos_objetivo[]` de HU-002. |
| Mock | <img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/b1e1826e-d099-4c85-9d08-a1da3f4cb173" /> |
| Puntos de historia | 8 |
| Valor de negocio | 5 |
| Responsable | Hernán David Álvarez Caballero |

## Revisión

| Atributo                | Comentario | Realizado por |
| ----------------------- | ---------- | ------------- |
| Independiente           | La historia de usuario no tiene dependencias. | Adrián Becerra |
| Negociable              | La historia de usuario no se puede negociar porque no define el resultado obtenido de ejecutar la historia (El para). | Adrián Becerra |
| Valiosa                 | La historia de usuario agrega valor al negocio. | Adrián Becerra |
| Estimable               | La historia de usuario tiene un alcance que se puede estimar. | Adrián Becerra |
| Suficientemente pequeña | La historia de usuario tiene un alcance concreto y no es grande. | Adrián Becerra |
| Testeable               | La historia de usuario se puede probar. | Adrián Becerra |

## Observaciones adicionales

| Atributo    | Comentario | Realizado por |
| ----------- | ---------- | ------------- |
| Completo    | El nombre debe representar una acción (Ej.: Crear plan de ventas) | Adrián Becerra |
|             | Se podría manejar los SLA como requisitos de calidad | Adrián Becerra |