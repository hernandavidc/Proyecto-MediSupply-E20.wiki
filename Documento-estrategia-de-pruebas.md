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

### 2.3 Presupuesto de pruebas

#### 2.3.1 Recursos Humanos

**Equipo de Arquitectura (Fase 1 - Semanas 1-8):**
- **4 Arquitectos de Software** (160 horas totales)
- **Experiencia requerida:**
  - Mínimo 5 años en desarrollo de sistemas empresariales
  - Experiencia en arquitecturas de microservicios y APIs REST
  - Conocimiento en frameworks de testing (Jest, JUnit, Selenium)
  - Experiencia en sistemas de supply chain o ERP
  - Conocimiento en normativas del sector salud (deseable)

**Roles específicos:**
- **Arquitecto Lead:** Coordinación general y decisiones técnicas
- **Especialista en Testing:** Diseño de estrategias y automatización
- **Especialista en Performance:** Optimización y pruebas de carga
- **Especialista en Desarrollo:** Implementación de controles de seguridad

**Equipo de Desarrollo (Fase 2 - Semanas 9-16):**
- **4 Desarrolladores Full-Stack** (160 horas totales)
- **Experiencia requerida:**
  - Mínimo 3 años en desarrollo web y móvil
  - Experiencia en TDD/BDD y testing automatizado
  - Conocimiento en tecnologías seleccionadas por el equipo
  - Experiencia en CI/CD y DevOps

**Roles específicos:**
- **Tech Lead:** Coordinación técnica y arquitectura de la solución
- **Backend Developer:** APIs, base de datos, lógica de negocio
- **Frontend Developer:** Interfaces web y móviles

**Tiempo disponible:** 4 horas/día por persona, dedicación 100% al proyecto

#### 2.3.2 Recursos Computacionales

**Infraestructura de Desarrollo:**
- 4 estaciones de trabajo de desarrollo (mínimo 16GB RAM, SSD)
- Acceso a servicios en la nube (según stack tecnológico seleccionado)
- Repositorio Git con CI/CD configurado

**Infraestructura de Testing:**
- Ambientes de desarrollo en local y staging en la nube
- Servidores para aplicación web (escalables según demanda)
- Base de datos con capacidad para datos sintéticos de prueba
- Load balancers y servicios de monitoreo

**Dispositivos para Testing Móvil:**
- Dispositivos Android: Emulador Google Pixel
- Emuladores/simuladores para testing automatizado

**Herramientas de Testing:**
- Frameworks de testing automatizado (open source prioritario)
- Herramientas de performance testing (JMeter)
- Herramientas de análisis de código y seguridad
- Servicios de integración continua

#### 2.3.3 Recursos Económicos para la contratación de servicios/personal

**Servicios en la Nube:**
- Estimado según el stack tecnológico seleccionado por el equipo
- Prioridad en servicios con tier gratuito o de bajo costo
- Escalabilidad bajo demanda para demos y testing de carga

**Licencias de Software:**
- Prioridad en herramientas open source
- Licencias de desarrollo gratuitas cuando estén disponibles
- Servicios de testing en la nube (con límites de uso apropiados)

**Servicios de Terceros:**
- APIs de validación de datos (si requeridas y costo-efectivas)
- Servicios de notificaciones (con tier gratuito)
- Servicios de mapas y geolocalización (Google Maps API tier gratuito)
