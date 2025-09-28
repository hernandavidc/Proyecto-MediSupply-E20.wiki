Identificador | SEC-01
-- | --
Nombre | Acceso y gestión básica de roles
Descripción | Como administrador del sistema quiero que los usuarios se autentiquen bajo uno de los tres roles definidos (Administrador, Vendedor o Cliente institucional) para que accedan únicamente a las funcionalidades de su rol y así garantizar orden, simplicidad y seguridad básica en la aplicación.
Módulo relacionado | Seguridad y control de acceso
Criterios de aceptación | - El sistema debe permitir registrar usuarios con uno de los tres roles disponibles: **Administrador, Vendedor, Cliente institucional**.<br>- Al iniciar sesión, el usuario debe ser redirigido automáticamente a la interfaz que corresponde a su rol (ej. panel de administración, vista de vendedor o vista de cliente).<br>- Si un usuario intenta acceder a una funcionalidad que no corresponde a su rol, el sistema debe mostrar un mensaje: *"Acceso restringido: esta función no está habilitada para su perfil."*.<br>- La interfaz debe mostrar en el encabezado o menú el rol activo para evitar confusión.<br>- La pantalla de login debe incluir validación de credenciales y redirección segura.<br>- No se requiere auditoría avanzada ni trazabilidad en esta versión, pero el diseño debe permitir extender a futuro.
Mock | <img width="600" alt="Mock Roles Básicos" src="https://github.com/user-attachments/assets/ea5b04a5-roles-permisos.png" /> |
| Puntos de historia | 8 |
| Responsable | Miguel Ruiz |

---

## Revisión (INVEST)

| Atributo                | Comentario | Realizado por |
| ----------------------- | ---------- | ------------- |
| Independiente           | No depende de otras HU, es transversal al sistema. | Miguel Ruiz |
| Negociable              | Puede ajustarse en criterios o diseño de interfaz sin afectar el core. | Miguel Ruiz |
| Valiosa                 | Aporta valor porque garantiza orden y control básico de acceso. | Miguel Ruiz |
| Estimable               | Alcance concreto, permite estimación de esfuerzo realista. | Miguel Ruiz |
| Suficientemente pequeña | Limitada a autenticación + redirección por rol, implementable en un sprint. | Miguel Ruiz |
| Testeable               | Probable mediante pruebas de inicio de sesión con distintos roles y validación de accesos restringidos. | Miguel Ruiz |

---

## Escenarios de prueba

1. **Administrador** inicia sesión → entra al panel de gestión (proveedores, productos, vendedores, planes de venta).  
2. **Vendedor** inicia sesión → accede a la vista móvil de clientes, rutas, pedidos y recomendaciones.  
3. **Cliente institucional** inicia sesión → accede a la vista de pedidos, entregas programadas y devoluciones.  
4. **Usuario con rol válido** intenta abrir URL de otro rol → mensaje de acceso restringido.  
5. **Usuario no registrado** o credenciales incorrectas → mensaje de error de autenticación.  
6. **Prueba de usabilidad**: encabezado debe mostrar el rol activo para confirmar la identidad del acceso.  
7. **Prueba de escalabilidad**: el sistema debe permitir registrar múltiples usuarios en cada rol sin conflictos.  

---

## Observaciones adicionales

| Atributo    | Comentario | Realizado por |
| ----------- | ---------- | ------------- |
| Completo    | La HU cubre contexto, criterios, pruebas y diseño esperado. | Miguel Ruiz |
| Consistente | Se alinea con el modelo de seguridad definido en el enunciado del proyecto. | Miguel Ruiz |
| Escalable   | Aunque inicial, el diseño permite crecer a más roles en futuras versiones. | Miguel Ruiz |
