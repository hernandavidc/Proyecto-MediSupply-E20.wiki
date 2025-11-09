| Identificador | MSCM‐HU‐FV‐002‐MOV |
| -- | -- |
Nombre | Consultar ruta de visitas
Descripción | Como vendedor quiero visualizar mi ruta de visitas programada con tiempos estimados de desplazamiento, para optimizar mi itinerario diario y cumplir con los tiempos pactados con cada cliente.
Criterios de aceptación | - El cálculo de desplazamientos debe ser preciso con base en geolocalización.<br>- El orden optimizado debe sugerirse automáticamente.<br>- La vista debe incluir un **selector de fecha** (calendario o input tipo date) que permita al vendedor consultar rutas de visitas en diferentes días.<br>- Por defecto, la fecha seleccionada debe ser el día actual.<br>- Si el usuario selecciona una fecha sin visitas programadas, el sistema debe mostrar el mensaje: *“No hay visitas programadas para esta fecha”*.
Mock | <img width="269" height="546" alt="Captura de pantalla 2025-08-10 a la(s) 12 35 34 p  m" src="https://github.com/user-attachments/assets/a5766913-05b8-4b43-ba75-07567911b3b9" /> |
| Puntos de historia | 13 |
| Valor de negocio | 4 |
| Responsable | Adrián Francisco Becerra Arias |

## Revisión

| Atributo                | Comentario | Realizado por |
| ----------------------- | ---------- | ------------- |
| Independiente           | La historia de usuario no tiene dependencias. | Adrián Becerra |
| Negociable              | La historia de usuario esta sujeta a la negociación. | Adrián Becerra |
| Valiosa                 | La historia de usuario agrega valor al negocio. | Adrián Becerra |
| Estimable               | Para que la historia de usuario sea estimable es importante refinar los criterios de aceptación. | Adrián Becerra |
| Suficientemente pequeña | La historia de usuario tiene un alcance concreto y no es grande. | Adrián Becerra |
| Testeable               | Apenas se pueda corregir los criterios de aceptación la historia tendrá la capacidad de ser probada. | Adrián Becerra |

## Observaciones adicionales

| Atributo | Comentario | Realizado por |
| ----------- | -- | -- |
| Completo    | El nombre debe representar una acción (Ej.: Consultar ruta de visitas) | Adrián Becerra |
| Consistente | La consulta debe tardar ≤2 segundos: Es un requisito de calidad y no debería ser un criterio de aceptación. | Adrián Becerra |