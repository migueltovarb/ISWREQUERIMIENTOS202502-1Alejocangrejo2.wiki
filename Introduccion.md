# **1. Introducción**

## 1.1 Propósito

El presente documento de Especificación de Requisitos de Software describe los requerimientos funcionales y no funcionales de un Sistema de Gestión de Turnos en Laboratorios, versión 1.0.
El propósito del documento es definir de manera clara y precisa los comportamientos y restricciones del software, estableciendo una comprensión común entre el cliente y el equipo desarrollador.

El alcance se limita al componente de software que permitirá gestionar la reserva de computadoras y espacios en laboratorios de cómputo mediante franjas horarias predefinidas. El sistema permitirá controlar el aforo, administrar equipos, notificar cambios en la disponibilidad, registrar eventos de uso y permitir a los administradores bloquear equipos en mantenimiento. Asimismo, incluye la gestión de usuarios, registro de reservas, cancelaciones y generación de reportes básicos sobre el uso del laboratorio.

## 1.2 Convenciones del documento

Para el presente documento se adoptarán las siguientes convenciones:

**HU-XXX: Historia de Usuario**

**EC-XXX: Escenario de Calidad**

**RQ-XXX: Requerimiento Funcional**

**RNF-XXX: Requerimiento No Funcional**

## 1.3 Audiencia y Sugerencias

El presente documento está dirigido a las siguientes audiencias:

-Cliente: Para revisar la completitud y pertinencia de los requerimientos expuestos
Equipo de desarrollo: Comprender las funcionalidades y restricciones que deben implementarse en el proyecto
Equipo de pruebas: Diseñar los casos de prueba que verifiquen el cumplimiento de cada función del proyecto

-Se recomienda que el lector lea el documento de forma secuencial. Antes de analizar los requerimientos, es importante documentarse con la descripción general que encontrará en el inciso 2 para comprender las principales características, funciones y entidades que participarán en la realización del Sistema de Gestión de Turnos en Laboratorios.

## 1.4 Alcance del producto

El Sistema de Gestión de Turnos en Laboratorios proporcionará una plataforma digital que permita administrar de manera automatizada la reserva y disponibilidad de equipos de cómputo en laboratorios académicos, optimizando el uso del espacio y garantizando un control adecuado del aforo y mantenimiento de los equipos.

El software permitirá:

-Administrar la información de usuarios (estudiantes y administradores).

-Permitir la reserva de computadores o espacios por franjas horarias específicas.

-Controlar el aforo del laboratorio impidiendo reservas cuando se alcance el límite permitido.

-Registrar automáticamente las reservas, cancelaciones y cambios de disponibilidad.

-Enviar notificaciones a los estudiantes cuando un equipo se libere, sea bloqueado o presente cambios relevantes.

-Permitir a los administradores bloquear equipos por mantenimiento y retirarlos temporalmente de la disponibilidad.

-Generar reportes básicos sobre el uso del laboratorio, reservas realizadas, cancelaciones y disponibilidad.

-El documento no contemplará el desarrollo o implementación de dispositivos físicos dentro del laboratorio. Se centra únicamente en la especificación de requisitos de software para la construcción del proyecto y sus funcionalidades.

## 1.5 Referencias

Wiegers, Karl E. (1999). Software Requirements Specification (SRS) Template. Copyright © 1999 by Karl E. Wiegers. Permission is granted to use, modify, and distribute this document. Recuperado de: https://dspmuranchi.ac.in/pdf/Blog/srs_template-ieee.pdf

ISO/IEC 25010:2011. Systems and Software Engineering — Systems and Software Quality Requirements and Evaluation (SQuaRE) — System and Software Quality Models. Recuperado de: https://iso25000.com/index.php/normas-iso-25000/iso-25010

Schwaber, Ken & Sutherland, Jeff. (2020). La Guía Scrum: La Guía Definitiva de Scrum — Las Reglas del Juego. Versión noviembre de 2020. Recuperado de: https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Spanish-Latin-South-American.pdf