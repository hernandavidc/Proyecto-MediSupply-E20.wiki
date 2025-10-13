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
        <li>
          <code>Condición de almacenamiento</code>: Se divide en la siguientes secciones para ampliar la información del tratamiento del producto. 
          <ul>
            <li>Temperatura de almacenamiento: Lista desplegable con valores entre -80°C hasta los 8°C</li>
            <li>Condiciones de húmedad: Descripción de las condiciones de húmedad necesarias para el producto.</li>
            <li>Luz: Descripción de las condiciones de luz necesarias para conservar el producto.</li>
            <li>Ventilación: Descripción de las condiciones de ventilación necesarios para conservar el producto.</li>
            <li>Seguridad: Descripción de las condiciones de seguridad que debe cumplir la bodega para conservar el producto a salvo.</li>
            <li>Envase: Descripción de las condiciones que debe cumplir el envase del producto para que conserve todas sus propiedades.</li>
          </ul>
        </li>
        <li>
          <code>Organización</code>: Criterios que debe cumplir la bodega para embalar los productos de forma que pueda ser encontrado de forma más rápida.
          <ul>
            <li>
              <p>Tipo de medicamento: Lista desplegable de los tipos de medicamentos. Los posibles valores son:</p>
              <table border="1">
                <thead>
                  <tr><th>#</th><th>Tipo de Medicamento</th></tr>
                </thead>
                <tbody>
                  <tr><td>1</td><td>Analgésicos</td></tr>
                  <tr><td>2</td><td>Antibióticos</td></tr>
                  <tr><td>3</td><td>Antiinflamatorios</td></tr>
                  <tr><td>4</td><td>Antivirales</td></tr>
                  <tr><td>5</td><td>Antifúngicos</td></tr>
                  <tr><td>6</td><td>Antipiréticos</td></tr>
                  <tr><td>7</td><td>Antihistamínicos</td></tr>
                  <tr><td>8</td><td>Anticonvulsivos</td></tr>
                  <tr><td>9</td><td>Antidepresivos</td></tr>
                  <tr><td>10</td><td>Antipsicóticos</td></tr>
                  <tr><td>11</td><td>Antidiabéticos</td></tr>
                  <tr><td>12</td><td>Antihipertensivos</td></tr>
                  <tr><td>13</td><td>Anticoagulantes</td></tr>
                  <tr><td>14</td><td>Antieméticos</td></tr>
                  <tr><td>15</td><td>Antiespasmódicos</td></tr>
                  <tr><td>16</td><td>Broncodilatadores</td></tr>
                  <tr><td>17</td><td>Corticoides</td></tr>
                  <tr><td>18</td><td>Diuréticos</td></tr>
                  <tr><td>19</td><td>Inmunosupresores</td></tr>
                  <tr><td>20</td><td>Vacunas</td></tr>
                  <tr><td>21</td><td>Otros</td></tr>
                </tbody>
              </table>
            </li>
            <li>Fecha de vencimiento: Valor de tipo fecha. En formato yyyy-mm-dd</li>
          </ul>
        </li>
        <li><code>Valor unitario</code>: Valor del medicamento expresado en dolares.</li>
        <li>
          <p><code>Certificaciones sanitarias</code>: Lista de chequeo con selección de mútiples valores como los listados a continuación:</p>
          <table border="1">
            <thead>
              <tr>
                <th>#</th>
                <th>Certificación Sanitaria</th>
              </tr>
            </thead>
            <tbody>
              <tr><td>1</td><td>Registro Sanitario</td></tr>
              <tr><td>2</td><td>Certificado de Buenas Prácticas de Manufactura (BPM/GMP)</td></tr>
              <tr><td>3</td><td>Certificado de Buenas Prácticas de Laboratorio (BPL/GLP)</td></tr>
              <tr><td>4</td><td>Certificado de Buenas Prácticas de Distribución (BPD/GDP)</td></tr>
              <tr><td>5</td><td>Certificado de Análisis de Lote</td></tr>
              <tr><td>6</td><td>Certificado de Farmacovigilancia</td></tr>
              <tr><td>7</td><td>Certificado de Producto Farmacéutico (CPP)</td></tr>
              <tr><td>8</td><td>Certificado de Libre Venta</td></tr>
              <tr><td>9</td><td>Certificado de Cumplimiento Normativo</td></tr>
              <tr><td>10</td><td>Certificado de Estabilidad</td></tr>
              <tr><td>11</td><td>Certificado de Bioequivalencia/Biodisponibilidad</td></tr>
              <tr><td>12</td><td>Certificado de Origen</td></tr>
            </tbody>
          </table>
        </li>
      </ul>
      <strong>Carga masiva (CSV/Excel) / Columnas requeridas</strong><br>
      <ul>
        <li><code>sku</code></li>
        <li><code>nombre_producto</code></li>
        <li><code>proveedor_id</code></li>
        <li><code>condicion_almacenamiento</code></li>
        <li><code>valor_unitario_usd</code></li>
        <li><code>certificaciones_sanitarias</code> <em>(lista separada por “;”)</em></li>
        <li><code>tiempo_entrega_estandar_dias</code></li>
        <li><code>ficha_tecnica_url</code> <em>(opcional)</em></li>
      </ul><br>
      <strong>Validaciones</strong><br>
      <ul>
        <li><code>SKU</code>:
          <ul>
            <li>Dato obligatorio.</li>
            <li>Debe ser un valor único para cada producto que ofrece el proveedor.</li>
            <li>El dato no puede contener el valor 0 (cero) en su estructura.</li>
          </ul>
        </li>
        <li><code>Condición de almacenamiento</code>: Los valores para cada condición de almacenamiento son obligatorios; sin embargo, sino no se tiene información sobre alguna condición, el sistema registrará por defecto el enunciado <i>No aplica</i>.</li>
        <li>
          <p><code>Valor unitario</code>:</p>
          <ul>
            <li>Dato obligatorio.</li>
            <li>Debe ser un valor mayor a 0 (cero).</li>
            <li>El valor debe estar expresado en dólares americanos (USD).</li>
            <li>El valor debe ser numérico con 2 decimales.</li>
        </li>
        <li>Archivo masivo: estructura exacta de columnas; filas inválidas → reporte de errores por línea; no se persiste parcial si se marca “rechazar lote ante errores”.</li>
      </ul>
      <strong>Reglas de negocio</strong><br>
      - Producto debe heredar restricciones logísticas según <code>condicion_almacenamiento</code> para uso en rutas.<br>
      - Un producto solo puede asociarse a proveedores con certificaciones compatibles; si no, bloquear con mensaje. carga masiva de catálogo externo en <strong>≤3 s</strong>.<br>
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
    <td>8</td>
  </tr>
  <tr>
    <th>Valor de negocio</th>
    <td>5</td>
  </tr>
  <tr>
    <th>Responsable</th>
    <td>Dario Alexander Buitrago Corredor</td>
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