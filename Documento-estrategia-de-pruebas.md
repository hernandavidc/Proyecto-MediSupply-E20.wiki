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
<img width="3840" height="1779" alt="Untitled diagram _ Mermaid Chart-2025-08-17-232220" src="https://github.com/user-attachments/assets/36b8806f-ac71-4fef-af6a-bf91568d595b" />

### 1.6 Diagrama de Contexto
Se comparte el [link editable en Draw.io](https://drive.google.com/file/d/1vvIrNlyuhTzc9GbftqbcmBvheAag0NdI/view?usp=sharing) y el [fichero PNG](https://drive.google.com/file/d/1zutw2srreS-yfGzlHRuoy53h4O3QHFbE/view?usp=sharing)

<img width="100%" alt="modelo_de_contexto drawio" src="https://github.com/user-attachments/assets/dc26835b-e64c-4a92-b144-27e5d1b96a30" />

### 1.7 Modelo de Datos
Se comparte el [link editable en Draw.io](https://drive.google.com/file/d/1BJ26HbNhlbfJpArsfDVahQoVrBn1Hjvj/view?usp=sharing) y el [fichero SVG](https://drive.google.com/file/d/197__VDzVmFOKZLU5V2nYIqH7Bq8Yd_kf/view?usp=sharing), el cual se puede descargar para visualizarlo mejor desde un navegador.

![modelado_de_datos drawio](https://github.com/user-attachments/assets/6d0f2093-5303-46a2-b047-c49433005e7a)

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

### 2.4 TNT (Técnicas, Niveles y Tipos) de pruebas

#### Técnicas de Prueba

**Caja Negra** - *Objetivo: Validación funcional sin conocimiento del código interno*
- Aplicación: Testing de interfaces de usuario web y móvil
- Casos de uso: Validación de flujos de registro de proveedores, creación de pedidos
- Relación con objetivos: Asegura cumplimiento de requisitos funcionales (Sección 2.1)

**Caja Blanca** - *Objetivo: Validación estructural del código*
- Aplicación: Testing unitario de componentes críticos
- Casos de uso: Algoritmos de generación de rutas, lógica de inventario
- Relación con objetivos: Contribuye a la meta de 80% cobertura de código (Sección 2.1)

**Caja Gris** - *Objetivo: Combinación de validación funcional y estructural*
- Aplicación: Testing de integración entre módulos
- Casos de uso: Sincronización web-móvil, integración con APIs externas
- Relación con objetivos: Valida integración correcta entre componentes (Sección 2.1)

#### Niveles de Prueba
**Unitarias** - *Objetivo: Validación de componentes individuales*
- Aplicación: Funciones, métodos, componentes aislados
- Alcance: Lógica de negocio, utilidades, validadores
- Relación con objetivos: Base para cobertura de código ≥80% (Sección 2.1)

**Integración** - *Objetivo: Validación de interfaces entre componentes*
- Aplicación: APIs, comunicación entre módulos, base de datos
- Alcance: Web-móvil sync, integración con servicios externos
- Relación con objetivos: Asegura funcionamiento conjunto de componentes (Sección 2.1)

**Sistema** - *Objetivo: Validación del sistema completo*
- Aplicación: Flujos end-to-end, escenarios de negocio completos
- Alcance: Todas las funcionalidades core en ambiente integrado
- Relación con objetivos: Valida 100% de funcionalidades mínimas (Sección 2.1)

**Aceptación** - *Objetivo: Validación de requisitos de negocio*
- Aplicación: Casos de uso con stakeholders, criterios de aceptación
- Alcance: Demostración final, validación con usuarios representativos
- Relación con objetivos: Confirma viabilidad para demostración a inversionistas (Sección 2.1)

#### Tipos de Prueba

**Funcionales** - *Objetivo: Validación de comportamiento esperado*
- Aplicación: Todas las funcionalidades core especificadas
- Alcance: Registro, consultas, creación de pedidos, generación de rutas
- Relación con objetivos: Core del cumplimiento de funcionalidades mínimas (Sección 2.1)

**Performance** - *Objetivo: Validación de requisitos de rendimiento*
- Aplicación: Consultas ≤2 segundos, 100-400 pedidos/minuto
- Alcance: APIs críticas, consultas de inventario, procesamiento de pedidos
- Relación con objetivos: Cumplimiento de SLAs específicos (Sección 2.1)

**Seguridad** - *Objetivo: Validación de controles de seguridad*
- Aplicación: Autenticación, autorización, cifrado de datos
- Alcance: APIs, interfaces de usuario, almacenamiento de datos
- Relación con objetivos: Requisito crítico para sistemas médicos (Sección 2.1)

**Usabilidad** - *Objetivo: Validación de experiencia de usuario*
- Aplicación: Interfaces web y móviles
- Alcance: Navegación intuitiva, eficiencia de tareas
- Relación con objetivos: Asegura adopción efectiva por usuarios finales (Sección 2.1)

**Compatibilidad** - *Objetivo: Validación en diferentes plataformas*
- Aplicación: Navegadores web, dispositivos móviles
- Alcance: Chrome, Firefox, Safari, Android, iOS
- Relación con objetivos: Maximiza alcance de la solución (Sección 2.1)

**Regresión** - *Objetivo: Validación de que cambios no rompen funcionalidad existente*
- Aplicación: Suite automatizada de casos críticos
- Alcance: Funcionalidades previamente validadas
- Relación con objetivos: Mantiene calidad durante desarrollo iterativo (Sección 2.1)

### 2.5 Distribución de Esfuerzo

Descripción de la distribución de esfuerzo durante las dos fases del proyecto, considerando la metodología iterativa y los recursos disponibles:

#### Fase 1 - Arquitectura (Semanas 1-8) - 40% del esfuerzo total

**Semanas 1-2: Setup y Planificación (25% de Fase 1)**
- **Recursos:** 4 arquitectos × 04 horas = 160 horas
- **Actividades TNT:**
 - Finalización de casos de prueba unitarias y de integración
 - Setup de herramientas de testing automatizado
 - Configuración de CI/CD pipeline
- **Entregables:** Infrastructure as Code, casos de prueba base documentados

**Semanas 3-4: Pruebas de Concepto (30% de Fase 1)**
- **Recursos:** 4 arquitectos × 40 horas = 160 horas
- **Actividades TNT:**
 - Pruebas de concepto de componentes críticos (caja blanca)
 - Validación de performance en arquitectura propuesta
 - Testing de integración con servicios externos simulados
- **Entregables:** POCs validados, métricas de performance base

**Semanas 5-6: Implementación de Testing Framework (25% de Fase 1)**
- **Recursos:** 4 arquitectos × 40 horas = 160 horas
- **Actividades TNT:**
 - Implementación de framework de pruebas unitarias
 - Setup de herramientas de pruebas de performance
 - Configuración de entornos de testing
- **Entregables:** Framework de testing operativo, ambientes configurados

**Semanas 7-8: Validación y Documentación (20% de Fase 1)**
- **Recursos:** 4 arquitectos × 40 horas = 160 horas
- **Actividades TNT:**
 - Validación completa de la arquitectura mediante pruebas
 - Documentación de estándares y procesos de testing
 - Handover al equipo de desarrollo
- **Entregables:** Documentación técnica, baseline de calidad establecido

#### Fase 2 - Desarrollo y Testing (Semanas 9-16) - 60% del esfuerzo total

**Semanas 9-10: Desarrollo con Testing Continuo (25% de Fase 2)**
- **Recursos:** 4 desarrolladores × 40 horas = 160 horas
- **Actividades TNT:**
 - Pruebas unitarias continuas (TDD approach)
 - Pruebas de integración entre módulos en desarrollo
 - Setup de testing automatizado para módulos web
- **Distribución de esfuerzo:** 60% desarrollo, 40% testing
- **Entregables:** Módulos web básicos con suite de pruebas

**Semanas 11-12: Desarrollo Móvil y Testing de Sistema (30% de Fase 2)**
- **Recursos:** 4 desarrolladores × 40 horas = 160 horas
- **Actividades TNT:**
 - Desarrollo de aplicaciones móviles con testing unitario
 - Pruebas de sistema end-to-end (caja negra)
 - Testing de sincronización web-móvil (caja gris)
- **Distribución de esfuerzo:** 50% desarrollo, 50% testing
- **Entregables:** Aplicaciones móviles, casos end-to-end automatizados

**Semanas 13-14: Testing No Funcional (25% de Fase 2)**
- **Recursos:** 4 desarrolladores × 40 horas = 160 horas
- **Actividades TNT:**
 - Pruebas de performance y carga
 - Pruebas de seguridad y penetración
 - Testing de usabilidad con usuarios representativos
- **Distribución de esfuerzo:** 30% desarrollo, 70% testing
- **Entregables:** Validación de requisitos no funcionales

**Semanas 15-16: Testing de Aceptación y Entrega (20% de Fase 2)**
- **Recursos:** 4 desarrolladores × 40 horas = 160 horas
- **Actividades TNT:**
 - Pruebas de aceptación actuando como stakeholders
 - Testing exploratorio final
 - Pruebas de regresión completa
 - Preparación de demostración
- **Distribución de esfuerzo:** 20% desarrollo, 80% testing
- **Entregables:** Prototipo aprobado, documentación de testing

#### Distribución por Tipo de Actividad TNT (Total 16 semanas)

**Pruebas Automatizadas (60% del esfuerzo total):**
- Unitarias: 20% - Continuas durante desarrollo
- Integración: 15% - Fases de integración de módulos
- Sistema automatizado: 15% - Casos críticos automatizados
- Performance: 10% - Validación de SLAs

**Pruebas Manuales (25% del esfuerzo total):**
- Exploratorias: 10% - Sesiones estructuradas semanales
- Usabilidad: 8% - Testing con usuarios reales
- Aceptación: 7% - Validación final con stakeholders

**Setup y Mantenimiento (15% del esfuerzo total):**
- Configuración de herramientas: 8%
- Mantenimiento de ambientes: 4%
- Documentación y reportes: 3%

#### Asignación de Recursos por Actividad

- **Arquitecto Lead:** Coordinación, pruebas de concepto, validación arquitectónica
- **Especialista en Testing:** Framework de pruebas, automatización, CI/CD
- **Especialista en Performance:** Pruebas de carga, optimización, monitoreo
- **Especialista en desarrollo:** Pruebas de seguridad, validación de calidad

Durante la Fase 2, los roles se adaptan al desarrollo:
- **Tech Lead:** Coordinación técnica, integración, arquitectura de implementación
- **Backend Developer:** APIs, lógica de negocio, pruebas unitarias backendm, testing automatizado, validación end-to-end
- **Frontend Developer:** Interfaces, UX, pruebas unitarias frontend, testing automatizado, validación end-to-end
