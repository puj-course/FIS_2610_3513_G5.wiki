## Nombre de la startup 
StudyHub

## Nombre de Proyecto
Sistema Integral de Gestión Académica Universitaria

## Integrantes
**Nombre:** Federico Mejía
**Rol:** DevOps Engineer

**Nombre:** Valeria Gómez
**Rol:** Quality Assurer Lead & Product Owner

**Nombre:** Matias Mendoza
**Rol:** Configuration Manager

**Nombre:** Sarah Barrero
**Rol:** SCRUM Master

**Nombre:** Manuel Movilla
**Rol:** Sprint Planner

## Introducción

Este proyecto propone el desarrollo de una aplicación universitaria centralizada cuyo objetivo es mejorar la organización académica de los estudiantes mediante la integración de múltiples plataformas institucionales, correos electrónicos y aplicaciones externas en un único sistema.

Actualmente, la información académica suele encontrarse dispersa en distintos sistemas (campus virtual, correo institucional, calendarios, plataformas de mensajería), lo que dificulta su seguimiento y gestión eficiente.

El proyecto se encuentra actualmente en fase de análisis y diseño, sin implementación desarrollada hasta el momento.

## Objetivo del proyecto
**Objetivo general**

Desarrollar una aplicación que centralice y organice la información académica del estudiante universitario, facilitando la gestión del tiempo, materias, evaluaciones y comunicaciones relevantes.

**Objetivos específicos**

Integrar información proveniente de plataformas académicas, correos y aplicaciones externas.

Mejorar el uso del calendario académico mediante eventos automáticos y recordatorios.

Permitir la gestión y seguimiento de materias cursadas.

Calcular y visualizar el progreso de notas por materia.

Ofrecer un sistema de reseñas de materias y profesores.

Notificar al usuario sobre tareas, entregas o eventos académicos pendientes o emergentes.

## Alcance del proyecto
**Incluye**

Gestión de materias (inscripción, estado, progreso).

Visualización de calendario académico unificado.

Cálculo de notas por materia.

Sistema de notificaciones académicas.

Reseñas y valoraciones de materias y/o docentes.

Integración con correos y plataformas académicas (simulada o parcial).

**No incluye**

Reemplazo de sistemas oficiales de la universidad.

Modificación de datos académicos institucionales.

Integraciones reales con sistemas privados sin APIs públicas.

Funcionalidades administrativas (gestión docente o institucional).

## Requisitos del sistema
**Requisitos funcionales**

RF1: El sistema permitirá al usuario registrar y gestionar sus materias.

RF2: El sistema mostrará un calendario académico unificado.

RF3: El sistema permitirá calcular el promedio y progreso de una materia.

RF4: El sistema enviará notificaciones sobre tareas o eventos próximos.

RF5: El sistema permitirá realizar y visualizar reseñas de materias o profesores.

**Requisitos no funcionales**

Usabilidad: interfaz simple e intuitiva.

Rendimiento: respuesta rápida ante consultas comunes.

Seguridad: protección de datos personales del usuario.

Escalabilidad: posibilidad de agregar nuevas integraciones en el futuro.

## Diseño propuesto

La aplicación se plantea bajo una arquitectura cliente-servidor, con una aplicación cliente (web o móvil) que consume una API central.

**Tecnologías tentativas**

Frontend: aplicación web o móvil (a definir).

Backend: API REST.

Base de datos: relacional o híbrida.

Servicios externos: correos electrónicos, calendarios, plataformas académicas (simulados en fase inicial).

El diseño es propuesto y sujeto a cambios durante el desarrollo.

## Plan de trabajo (propuesto)

Análisis de requerimientos

Diseño del sistema y arquitectura

Prototipo de interfaz

Implementación inicial

Pruebas básicas

Documentación final

## Riesgos y supuestos
**Riesgos**

Falta de APIs públicas para integraciones reales.

Complejidad en la normalización de información de distintas plataformas.

Limitaciones de tiempo del equipo.

**Supuestos**

Uso de datos simulados para pruebas.

Acceso constante a internet.

Usuarios con conocimientos básicos de aplicaciones digitales.

## Criterios de evaluación del proyecto

**El proyecto se considerará exitoso si:**

Permite gestionar materias y eventos académicos desde un único sistema.

Presenta información clara y organizada.

Cumple con los requisitos funcionales definidos.

Cuenta con documentación clara y actualizada.
