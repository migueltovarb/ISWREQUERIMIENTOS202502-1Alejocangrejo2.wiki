# **2. Descripción General del Sistema**

## **2.1 Contexto y Naturaleza del Producto**

El Sistema de Gestión de Turnos para Laboratorios surge como una iniciativa para modernizar la administración de recursos tecnológicos en entornos educativos. Se concibe como una aplicación web autónoma que reemplazará los procesos manuales actuales de asignación de espacios, introduciendo automatización, control en tiempo real y trazabilidad completa de las operaciones.

Esta solución se integra como un componente independiente dentro del ecosistema tecnológico institucional, diseñado para interoperar potencialmente con sistemas de autenticación existentes y plataformas de gestión académica. Su arquitectura modular permite una implementación escalable que puede adaptarse a múltiples laboratorios con configuraciones específicas.

**Diagrama de Contexto del Sistema** (Figura 1)  
#### por adjuntar

## **2.2 Capacidades Principales del Sistema**

El sistema proporcionará las siguientes funcionalidades centrales:

- **Gestión Inteligente de Reservas**: Asignación de equipos y espacios mediante un sistema de turnos por franjas horarias preconfiguradas
- **Control Dinámico de Aforo**: Monitoreo y limitación automática de la capacidad según parámetros establecidos por laboratorio
- **Administración de Mantenimientos**: Bloqueo temporal de recursos por mantenimiento preventivo o correctivo
- **Generación de Reportes Analíticos**: Exportación de datos de uso en formatos PDF y Excel con múltiples criterios de filtrado
- **Sistema de Notificaciones**: Comunicación proactiva con usuarios sobre cambios de estado y disponibilidad
- **Métricas en Tiempo Real**: Dashboard administrativo con indicadores de ocupación y utilización

**Flujo Funcional del Sistema** (Figura 2)  
#### por adjuntar

## **2.3 Perfiles de Usuario y Características**

### **Perfil Administrativo (Alto Nivel de Acceso)**
- **Frecuencia de Interacción**: Uso continuo durante jornadas laborales
- **Expertisa Técnica**: Conocimientos intermedios en gestión de sistemas
- **Responsabilidades Primarias**: Configuración global, supervisión operativa, generación de reportes ejecutivos, gestión de incidencias
- **Privilegios de Seguridad**: Acceso completo a todos los módulos y funcionalidades

### **Perfil de Usuario Final (Acceso Operativo)**
- **Frecuencia de Interacción**: Uso periódico según necesidades académicas
- **Expertisa Técnica**: Habilidades digitales básicas
- **Responsabilidades Primarias**: Reserva de recursos, consulta de disponibilidad, gestión de turnos propios
- **Privilegios de Seguridad**: Acceso limitado a funcionalidades de autogestión

## **2.4 Entorno Tecnológico de Operación**

### **2.4.1 Plataforma de Hardware**
- **Cliente**: Estaciones de trabajo convencionales con capacidades de navegación web modernas
- **Servidor**: Infraestructura con capacidad de procesamiento para gestión concurrente de múltiples usuarios

### **2.4.2 Sistema Operativo y Dependencias**
- **Compatibilidad Multiplataforma**: Windows 10+, Linux Ubuntu 18.04+, macOS 10.15+
- **Entorno de Ejecución**: Navegadores web modernos (Chromium 90+, Firefox 85+, Safari 14+)
- **Conectividad**: Acceso a red local e internet para operaciones de sincronización

### **2.4.3 Plataforma de Despliegue**
- **Hosting Principal**: Vercel para despliegue automatizado y escalable
- **Base de Datos**: PostgreSQL en servicio cloud compatible con Vercel
- **Control de Versiones**: GitHub con integración continua para deployments automáticos
- **Dominio**: Configuración personalizada según requerimientos institucionales

## **2.5 Consideraciones de Diseño y Desarrollo**

### **2.5.1 Restricciones Técnicas**
- **Arquitectura**: Modelo cliente-servidor con separación clara de responsabilidades
- **Tecnologías Base**: Python 3.9+ como lenguaje de programación principal
- **Framework Web**: Django 4.2+ para desarrollo de backend y APIs
- **Base de Datos**: PostgreSQL 13+ para persistencia de información
- **Interfaz de Usuario**: Bootstrap 5 con diseño responsive y accesible

### **2.5.2 Estrategia de Implementación**
- **Despliegue**: Integración continua mediante Vercel-GitHub
- **Patrones de Diseño**: Arquitectura organizada y mantenible
- **Estándares de Código**: Buenas prácticas de desarrollo y código legible
- **Seguridad**: Autenticación de usuarios, validación de datos y protección contra accesos no autorizados
- **Accesibilidad**: Diseño inclusivo que prioriza la usabilidad para todos los usuarios

## **2.6 Material de Soporte al Usuario**

### **2.6.1 Documentación Entregable**
- **Manual de Usuario Final**: Guía comprehensiva de operación para estudiantes
- **Guía del Administrador**: Documentación técnica para personal administrativo
- **Tutoriales Interactivos**: Recorridos guiados para funcionalidades principales
- **FAQ Institucional**: Preguntas frecuentes y soluciones a incidencias comunes

### **2.6.2 Formatos y Estándares**
- **Documentación Digital**: PDF accesible y versión web responsive
- **Ayuda Contextual**: Tooltips y mensajes de ayuda integrados en la interfaz
- **Actualizaciones**: Ciclo de revisión semestral de documentación