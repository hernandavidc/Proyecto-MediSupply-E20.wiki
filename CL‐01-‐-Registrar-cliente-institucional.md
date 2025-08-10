# CL-01 - Registrar cliente institucional

Identificador | CL-01
-- | --
Nombre | Registrar cliente institucional
Descripción | Como cliente institucional quiero registrarme de forma rápida y validada automáticamente, para poder comenzar a realizar pedidos sin demoras administrativas.
Criterios de aceptación | - Validación automática de identificación tributaria.<br>- Registro en ≤1 segundo.<br>- Datos mínimos: nombre, NIT, dirección, contacto.
Mock | <img width="227" height="462" alt="Captura de pantalla 2025-08-10 a la(s) 4 28 00 p  m" src="https://github.com/user-attachments/assets/2bc6fd9d-4004-4c24-9661-2c7e726f60f4" />


## Revisión

| Atributo | Comentario | Realizado por |
| -- | -- | -- |
| Independiente | La historia de usuario no tiene dependencias | Adrián Becerra |
| Negociable | La historia de usuario esta sujeta a la negociación. | Adrián Becerra |
| Valiosa | La historia de usuario agrega valor al negocio. | Adrián Becerra |
| Estimable | Para que la historia de usuario sea estimable es importante refinar los criterios de aceptación. | Adrián Becerra |
| Suficientemente pequeña | La historia de usuario tiene un alcance concreto y no es grande. 
| Testeable | Apenas se pueda corregir los criterios de aceptación la historia tendrá la capacidad de ser probada. | Adrián Becerra |

## Observaciones adicionales

| Atributo | Comentario | Realizado por |
| -- | -- | -- |
| Completo | El nombre debe representar una acción (Ej.: Registrar cliente institucional) | Adrián Becerra |
|  | En el módulo de clientes, el cliente no es el que debería registrarse en el sistema sino el administrador del sistema debe ser el encargado de realizar esta acción. | Adrián Becerra |
Consistente | Número de identificación tributaria: ¿Qué vamos a validar? | Adrián Becerra |
|  | Registro <= 1 segundo: Es un requisito de calidad | Adrián Becerra |
|  | Datos mínimos: Se podría hablar mejor de datos requeridos | Adrián Becerra |