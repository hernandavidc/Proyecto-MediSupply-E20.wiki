| Identificador | HU-002 |
| -- | -- |
| Nombre | Cargar productos de forma individual |
Descripción | Como administrador quiero registrar productos de forma individual para consolidar el catálogo con la información técnica y regulatoria requerida de los productos ofrecidos por un proveedor.
Criterios de aceptación | **Formulario (alta individual) / Inputs**<br>- `sku` (texto; referencia del producto/“SKU” indicado en el PDF)<br>- `nombre_producto` (texto)<br>- `proveedor_id` (select; proveedor existente)<br>- `ficha_tecnica_archivo` (archivo PDF) *o* `ficha_tecnica_url` (URL)<br>- `condicion_almacenamiento` (select: **2–8°C, -20°C, -80°C, Ambiente**)<br>- `valor_unitario_usd` (decimal > 0)<br>- `certificaciones_sanitarias[]` (multi-select: **FDA, EMA, INVIMA, DIGEMID, COFEPRIS**)<br>- `tiempo_entrega_estandar_dias` (entero ≥0)<br>**Carga masiva (CSV/Excel) / Columnas requeridas**<br>- `sku`, `nombre_producto`, `proveedor_id`, `condicion_almacenamiento`, `valor_unitario_usd`, `certificaciones_sanitarias` *(lista separada por “;”)*, `tiempo_entrega_estandar_dias`, `ficha_tecnica_url` *(opcional)*<br>**Validaciones**<br>- `sku`: obligatorio, único por proveedor.<br>- `condicion_almacenamiento`: solo valores del PDF.<br>- `valor_unitario_usd`: número >0 (2 decimales).<br>- Archivo masivo: estructura exacta de columnas; filas inválidas → reporte de errores por línea; no se persiste parcial si se marca “rechazar lote ante errores”.<br>**Reglas de negocio**<br>- Producto debe heredar restricciones logísticas según `condicion_almacenamiento` para uso en rutas.<br>- Un producto solo puede asociarse a proveedores con certificaciones compatibles; si no, bloquear con mensaje. carga masiva de catálogo externo en **≤3 s** (según PDF).<br>**Auditoría**<br>- Registrar altas/ediciones y origen (manual o masivo).<br>**Errores controlados**<br>- CSV con códigos de error por fila; descarga del log de validación.
| Mock | <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b757b967-3ab2-4599-9ea2-11ea05af25ff" /> |
| Puntos de historia | 13 |
| Responsable |  |

## Revisión

| Atributo                | Comentario | Realizado por |
| ----------------------- | ---------- | ------------- |
| Independiente           | La historia de usuario no tiene dependencias. | Adrián Becerra |
| Negociable              | La historia de usuario esta sujeta a la negociación. | Adrián Becerra |
| Valiosa                 | La historia de usuario agrega valor al negocio. | Adrián Becerra |
| Estimable               | La historia de usuario se ve muy grande. Se podría dividir en la carga de productos de forma individual y otra historia de usuario para la carga de archivos de forma masiva. | Adrián Becerra |
| Suficientemente pequeña | La historia de usuario tiene un alcance grande. | Adrián Becerra |
| Testeable               | La historia de usuario se puede probar. | Adrián Becerra |

## Observaciones adicionales

| Atributo    | Comentario | Realizado por |
| ----------- | ---------- | ------------- |
| Completo    | El nombre debe representar una acción (Ej.: Cargar productos) | Adrián Becerra |