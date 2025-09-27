<table border="1">
  <tr>
    <th>Identificador</th>
    <td>HU-002</td>
  </tr>
  <tr>
    <th>Nombre</th>
    <td>Cargar productos de forma individual</td>
  </tr>
  <tr>
    <th>Descripción</th>
    <td>Como administrador quiero registrar productos de forma individual para consolidar el catálogo con la información técnica y regulatoria requerida de los productos ofrecidos por un proveedor.</td>
  </tr>
  <tr>
    <th>Criterios de aceptación</th>
    <td>
      <strong>Formulario (registro individual) / Datos de entrada</strong><br>
      <ul>
        <li><code>SKU</code>: Texto de tipo alfanumérico</li>
        <li><code>Nombre del producto</code>: Texto</li>
        <li><code>Proveedor</code>: Lista desplegable con los proveedores registrados en el sistema</li>
        <li><code>Ficha técnica</code>:
          <ul>
            <li>Puede ser un archivo en PDF con la información técnica del producto.</li>
            <li>Puede ser una URL que rediriga a la página donde se encuentre la información referente a la ficha técnica del producto.</li>
          </ul>
        </li>
        <li><code>condicion_almacenamiento</code> (select: <strong>2–8°C, -20°C, -80°C, Ambiente</strong>)</li>
        <li><code>valor_unitario_usd</code> (decimal > 0)</li>
        <li><code>certificaciones_sanitarias[]</code> (multi-select: <strong>FDA, EMA, INVIMA, DIGEMID, COFEPRIS</strong>)</li>
        <li><code>tiempo_entrega_estandar_dias</code> (entero ≥0)</li>
      </ul>
      <strong>Carga masiva (CSV/Excel) / Columnas requeridas</strong><br>
            - <code>sku</code>, <code>nombre_producto</code>, <code>proveedor_id</code>, <code>condicion_almacenamiento</code>, <code>valor_unitario_usd</code>, <code>certificaciones_sanitarias</code> <em>(lista separada por “;”)</em>, <code>tiempo_entrega_estandar_dias</code>, <code>ficha_tecnica_url</code> <em>(opcional)</em><br>

<strong>Validaciones</strong><br>
<ul>
   <li><code>SKU</code>:
     <ul>
       <li>Dato obligatorio.</li>
       <li>Debe ser un valor único para cada producto que ofrece el proveedor.</li>
       <li>El dato no puede contener el valor 0 (cero) en su estructura.</li>
     </ul>
   </li>
   <li><code>condicion_almacenamiento</code>: solo valores del PDF.</li>
   <li><code>valor_unitario_usd</code>: número >0 (2 decimales).</li>
   <li>Archivo masivo: estructura exacta de columnas; filas inválidas → reporte de errores por línea; no se persiste parcial si se marca “rechazar lote ante errores”.</li>
</ul>

<strong>Reglas de negocio</strong><br>
- Producto debe heredar restricciones logísticas según <code>condicion_almacenamiento</code> para uso en rutas.<br>
- Un producto solo puede asociarse a proveedores con certificaciones compatibles; si no, bloquear con mensaje. carga masiva de catálogo externo en <strong>≤3 s</strong> (según PDF).<br>

<strong>Auditoría</strong><br>
- Registrar altas/ediciones y origen (manual o masivo).<br>

<strong>Errores controlados</strong><br>
- CSV con códigos de error por fila; descarga del log de validación.
    </td>
  </tr>
  <tr>
    <th>Mock</th>
    <td><img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b757b967-3ab2-4599-9ea2-11ea05af25ff" /></td>
  </tr>
  <tr>
    <th>Puntos de historia</th>
    <td>13</td>
  </tr>
  <tr>
    <th>Responsable</th>
    <td></td>
  </tr>
</table>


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