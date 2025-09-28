<table border="1">
  <tr>
    <th>Identificador</th>
    <td>HU-005</td>
  </tr>
  <tr>
    <th>Nombre</th>
    <td>Cargar productos de forma másiva</td>
  </tr>
  <tr>
    <th>Descripción</th>
    <td>Como administrador quiero registrar productos de forma másiva para consolidar el catálogo con la información técnica y regulatoria requerida de los productos ofrecidos por un proveedor.</td>
  </tr>
  <tr>
    <th>Criterios de aceptación</th>
    <td>
      <p>El archivo debe cumplir con las siguientes condiciones para que se pueda cargar de forma satisfactoria:</p>
      <ul>
        <li>El archivo debe estar en formato CSV.</li>
        <li>Cada valor de la tupla debe estar separado por el simbolo pipeline (|)</li>
        <li>
          <p>El archivo debe contener las columnas requeridas en el orden especificado como se describe a continuación:</p>
          <ul>
            <li><code>sku</code></li>
            <li><code>nombre_producto</code></li>
            <li><code>proveedor_id</code></li>
            <li><code>ficha_tecnica_url</code>: Dato opcional. Solo se permite la URL donde se puede consultar el documento.</li>
            <li>
              <p><code>condicion_almacenamiento</code>: Cada valor de la condición de almacenamiento se identificará con la abreviatura <code>ca</code></p>
              <ul>
                <li>Temperatura de almacenamiento: <code>ca_temp</code></li>
                <li>Condiciones de húmedad: <code>ca_humedad</code></li>
                <li>Luz: <code>ca_luz</code></li>
                <li>Ventilación: <code>ca_ventilacion</code></li>
                <li>Seguridad: <code>ca_seguridad</code></li>
                <li>Envase: <code>ca_envase</code></li>
            </li>
            <li>
              <p><code>Organización</code>: Cada valor con respecto a la organización se identificará con la abreviatura <code>org</code></p>
              <ul>
                <li>Tipo de medicamento: <code>org_tipo_medicamento</code></li>
                <li>Fecha de vencimiento: <code>org_fecha_vencimiento</code></li>
              </ul>
            </li>
            <li><code>valor_unitario_usd</code></li>
            <li><code>certificaciones_sanitarias</code>: Lista separada por punto y coma (;)</li>
          </ul>
        </li> 
        <li>El archivo no debe contener filas con datos inválidos si se selecciona la opción de "rechazar lote ante errores".</li>
        <li>El sistema debe proporcionar un reporte de errores detallado por línea en caso de que existan filas inválidas.</li>
        <li>Todos los datos deben cumplir con los criterios de aceptación mencionados en la historia de usuario <a href="https://github.com/hernandavidc/Proyecto-MediSupply-E20/wiki/MSCM‐HU‐002‐WEB-‐-Cargar-productos-de-forma-individual">MSCM‐HU‐002‐WEB ‐ Cargar productos de forma individual</a></li>
      </ul>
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