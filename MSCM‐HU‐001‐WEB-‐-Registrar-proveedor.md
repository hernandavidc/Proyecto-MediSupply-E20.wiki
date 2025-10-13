Identificador | HU-001 |
-- | -- |
Nombre | Registro de proveedores (individual) |
Descripción | Como administrador quiero registrar y actualizar proveedores para asegurar el cumplimiento regulatorio y disponibilidad de los suministros en los 4 países.
Criterios de aceptación | **Formulario / Inputs**<br>- `razon_social` (texto)<br>- `paises_operacion[]` (multi-select: **Colombia, Perú, Ecuador, México**)<br>- `certificaciones_sanitarias[]` (multi-select: **FDA, EMA, INVIMA, DIGEMID, COFEPRIS**)<br>- `categorias_suministradas[]` (multi-select: **Medicamentos especiales/controlados, Insumos quirúrgicos y hospitalarios, Reactivos y pruebas diagnósticas, Equipos y dispositivos biomédicos, Otros (PPE, materiales varios)**)<br>- `capacidad_cadena_frio[]` (multi-select: **2–8°C, -20°C, -80°C, Ambiente**)<br>**Validaciones**<br>- `razon_social`: obligatorio, sin solo espacios.<br>- `paises_operacion[]`: ≥1 obligatorio (limitado a los 4 países del PDF).<br>- `certificaciones_sanitarias[]`: ≥1 obligatorio (solo de la lista del PDF).<br>- Listas multi-select admiten máximos lógicos (ej. sin duplicados).<br>**Reglas de negocio**<br>- La eliminación de un proveedor con productos asociados debe estar bloqueada con mensaje: “Proveedor con catálogo activo”.<br>- Cambios en `categorias_suministradas[]` aplican inmediatamente a validaciones de carga de productos.<br>**Auditoría**<br>- Registrar dif de campos en altas/ediciones (usuario, timestamp, antes/después).<br>**Errores controlados**<br>- Validación por campo; reintento no destructivo en fallas de red.
Mock |<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/1dba3db8-5e7e-4cd7-b58c-b0bb1eb62e9d" /> |
Puntos de historia | 13 |
| Valor de negocio | 5 |
Responsable | Miguel Enrique Ruiz Aldana |

### Tareas asociadas
- [x] #91 [Implementar funcionalidad de registro de proveedores en microservicio de usuarios (HU-001)](https://github.com/hernandavidc/Proyecto-MediSupply-E20/issues/91)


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
| Completo    | El nombre debe representar una acción (Ej.: Registrar proveedores de forma individual) | Adrián Becerra |
|             | Se podría manejar los SLA como requisitos de calidad | Adrián Becerra |