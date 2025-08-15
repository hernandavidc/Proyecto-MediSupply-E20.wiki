# Estrategia de Pruebas
## Sistema Integral de Gestión de Cadena de Suministros Médicos MediSupply

---

## 1. Aplicación Bajo Pruebas

### 1.1 Nombre Aplicación
**MediSupply - Sistema Integral de Gestión de Cadena de Suministros Médicos**

### 1.2 Versión
**v1.0 - Prototipo Funcional**

### 1.3 Descripción
MediSupply es una plataforma tecnológica integral que optimiza la cadena de suministros médicos para una empresa multinacional presente en Colombia, Perú, Ecuador y México. La solución incluye una aplicación web para gestión administrativa y aplicaciones móviles para fuerza de ventas y clientes institucionales, soportando la distribución de insumos médicos, medicamentos de alta complejidad y equipos biomédicos.

### 1.4 Funcionalidades Core

**Aplicación Web:**
- Registro de proveedores y carga de productos (individual y masivo)
- Registro de vendedores y creación de planes de venta
- Consulta de reportes e informes de los vendedores
- Consulta y localización de productos en bodegas
- Generación de rutas de entrega

**Aplicación Móvil – Fuerza de Ventas:**
- Consulta de clientes por parte de los vendedores
- Consulta de ruta de visita por fecha
- Registro de la visita de un cliente
- Creación de un pedido en línea con consulta de inventario en tiempo real
- Procesamiento de video y generación de recomendación

**Aplicación Móvil – Clientes:**
- Registro de cliente
- Creación de pedido
- Consulta de los estados de los pedidos
- Consulta de las entregas programadas

### 1.5 Diagrama de Arquitectura
*[Link al diagrama de arquitectura]*

### 1.6 Diagrama de Contexto
*[Link al diagrama de contexto]*

### 1.7 Modelo de Datos
*[Link al modelo de datos]*

### 1.8 Modelo de GUI
*[Link al modelo de GUI]*

## 2. Contexto de la estrategia de pruebas

### 2.1 Objetivos

Establecer cuáles son los objetivos que se esperan alcanzar durante el periodo de pruebas del sistema MediSupply:

**Enfoque Funcional:**
- Validar el cumplimiento del 100% de las funcionalidades mínimas especificadas para el prototipo
- Verificar la correcta integración entre módulos web y aplicaciones móviles
- Asegurar el correcto funcionamiento de los flujos críticos de negocio (registro de proveedores, gestión de pedidos, rutas de entrega)

**Enfoque No Funcional:**
- Verificar cumplimiento de requisitos de rendimiento: consultas ≤2 segundos, localización de productos ≤1 segundo, procesamiento de 100-400 pedidos/minuto
- Validar disponibilidad del sistema ≥99.95% durante las demostraciones
- Asegurar escalabilidad para soportar crecimiento proyectado (100% en productos activos, 300% en transacciones)

**Enfoque en Detección de Defectos:**
- Identificar y resolver defectos críticos que puedan comprometer la demostración
- Establecer baseline de calidad para fases posteriores del proyecto

**Enfoque en Cobertura:**
- Alcanzar ≥80% de cobertura de código en pruebas unitarias
- Cubrir 100% de los casos de uso críticos definidos para el prototipo
- Implementar pruebas e2e para validar integración entre módulos web y aplicaciones móviles

### 2.2 Duración de la iteración de pruebas

**Cronograma General:** 16 semanas divididas en 2 fases (Agosto 2025 - Diciembre 2025)

**Fase 1 - Arquitectura (Semanas 1-8):**
- Duración: 8 semanas (160 horas totales)
- Horario: 4 horas/día, 5 días/semana por persona
- Actividades de pruebas: Definición de estrategia, setup de herramientas, pruebas de concepto arquitectónico

**Fase 2 - Desarrollo y Testing (Semanas 9-16):**
- Duración: 8 semanas (160 horas totales)
- Horario: 4 horas/día, 5 días/semana por persona
- Actividades de pruebas: Ejecución de pruebas unitarias, integración, sistema y aceptación

**Distribución Semanal Detallada:**
- Semanas 1-4: Diseño de casos de prueba y configuración de infraestructura
- Semanas 5-8: Pruebas de concepto y validación arquitectónica
- Semanas 9-12: Pruebas continuas durante desarrollo (unitarias, usabilidad e integración)
- Semanas 13-15: Pruebas de sistema, seguridad y rendimiento
- Semana 16: Pruebas de aceptación final y preparación para demostración