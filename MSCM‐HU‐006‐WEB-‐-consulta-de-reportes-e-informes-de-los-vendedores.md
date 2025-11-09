| Identificador | HU-006 |
|---|---|
| **Nombre** | Consulta de reportes e informes de los vendedores |
| **Descripción** | Como gerente comercial quiero consultar reportes e informes detallados de los vendedores para monitorear el desempeño comercial, evaluar el cumplimiento de metas y tomar decisiones estratégicas basadas en datos de los 4 países de operación. |
| **Criterios de aceptación** | **Formulario / Inputs**<br>- `vendedor_id` (select: lista de vendedores activos por país)<br>- `pais[]` (multi-select: **Colombia, Perú, Ecuador, México**)<br>- `fecha_inicio` (date: visible si periodo_tiempo = "Personalizado")<br>- `fecha_fin` (date: visible si periodo_tiempo = "Personalizado")<br>- `categoria_producto[]` (multi-select: **Medicamentos especiales/controlados, Insumos quirúrgicos y hospitalarios, Reactivos y pruebas diagnósticas, Equipos y dispositivos biomédicos, Otros (PPE, materiales varios)**)<br><br>**Reportes generados**<br>- **Desempeño por vendedor**: cantidad de pedidos gestionados, valor total vendido, número de clientes atendidos, instituciones visitadas<br>- **Ventas por producto**: unidades vendidas, ingresos generados por categoría/SKU, productos más/menos vendidos<br>- **Historial de pedidos**: detalles de entregas, devoluciones, cumplimiento, tiempos de entrega<br>- **KPIs de productividad**: pedidos/mes por vendedor (meta: ~100), valor promedio gestionado (meta: ~$65,000), cartera atendida<br><br>**Validaciones**<br>- `periodo_tiempo`: obligatorio<br>- `fecha_inicio` y `fecha_fin`: obligatorios si periodo_tiempo = "Personalizado"; fecha_fin > fecha_inicio<br>- `tipo_reporte[]`: ≥1 obligatorio<br>- Rango de fechas máximo: 2 años<br>- Al menos un filtro de vendedor, país o zona debe estar seleccionado<br><br>**Reglas de negocio**<br>- Los reportes deben mostrar datos en tiempo real con desfase máximo de 30 minutos<br>- Generación de reportes debe completarse en ≤ 5 segundos<br>- Los datos deben estar segmentados por país y cumplir regulaciones locales<br>- Los usuarios solo pueden ver datos de vendedores de su área de responsabilidad<br><br>**Errores controlados**<br>- Manejo de timeouts en consultas complejas con mensaje informativo<br>- Validación de permisos por área geográfica/vendedores<br>- Mensaje de "Sin datos disponibles" cuando filtros no retornan resultados |
| **Mock** | <img width="880" height="791" alt="Image" src="https://github.com/user-attachments/assets/348adb1e-7fe6-4775-b07e-255b56f72867" /> |
| **Puntos de historia** | 21 |
| **Valor del negocio** | 4 | 
| **Responsable** | Dario Alexander Buitrago Corredor, Miguel Ruiz |

## Revisión
| Atributo | Comentario | Realizado por |
|---|---|---|
| **Independiente** | La historia de usuario no tiene dependencias críticas. Requiere datos de vendedores y pedidos ya registrados. | |
| **Negociable** | La historia de usuario está sujeta a la negociación. Se pueden ajustar tipos de reportes y KPIs según prioridades del negocio. | |
| **Valiosa** | La historia de usuario agrega valor significativo al negocio al permitir monitoreo de performance comercial y toma de decisiones basada en datos. | |
| **Estimable** | La historia de usuario tiene un alcance claro que se puede estimar considerando complejidad de consultas, generación de reportes y interfaz de usuario. | |
| **Suficientemente pequeña** | La historia de usuario tiene un alcance concreto enfocado en consulta y visualización de reportes existentes. | |
| **Testeable** | La historia de usuario se puede probar con datos sintéticos de vendedores, verificando generación de reportes, filtros y exportación. | |
