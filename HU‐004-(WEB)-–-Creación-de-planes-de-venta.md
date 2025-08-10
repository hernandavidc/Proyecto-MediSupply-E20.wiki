| Identificador | HU-004 |
| --- | --- |
| Nombre | Creación de planes de venta |
| Descripción | Como administrador quiero crear planes de venta por vendedor, definiendo periodo, país y productos objetivo. |
| Criterios de aceptación | **Campos (formulario):**<br>- `vendedor_id` (select de vendedores activos, obligatorio)<br>- `periodo` (select: **Q1, Q2, Q3, Q4**, obligatorio)<br>- `anio` (entero 4 dígitos, obligatorio)<br>- `pais` (select: **Colombia, Perú, Ecuador, México**, obligatorio)<br>- `productos_objetivo[]` (multi-select desde catálogo, obligatorio)<br>- `meta_monetaria_usd` (decimal > 0, opcional)<br>**Validaciones:** combinación vendedor + periodo + año + país única; productos deben existir.<br>**Reglas:** no permitir eliminar si está en ejecución.<br>**SLA:** ≤ 2 segundos por operación.<br>**Auditoría:** altas/ediciones con usuario y fecha. |
| Fuente de datos | CRUD del sistema; `vendedor_id` viene de HU-003 y `productos_objetivo[]` de HU-002. |
| Mock | <img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/b1e1826e-d099-4c85-9d08-a1da3f4cb173" /> |