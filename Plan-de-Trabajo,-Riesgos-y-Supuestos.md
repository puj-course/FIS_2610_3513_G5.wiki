# 📅 Plan de trabajo (Propuesto)
| Fase | Descripción |
|------|-------------|
| Análisis de requerimientos | Identificación de las necesidades del usuario objetivo, definición de funcionalidades principales y secundarias, y establecimiento del alcance del proyecto. |
| Diseño del sistema y arquitectura | Diseño de la arquitectura por capas del backend, modelo de datos, diagramas UML y definición de patrones de diseño a implementar. |
| Prototipo de interfaz | Creación de wireframes y mockups de las vistas principales: calendario, gestión de tareas, calificaciones y foro de reseñas. |
| Implementación inicial | Desarrollo del backend con Spring Boot, implementación del frontend y conexión con la base de datos. Integración de las funcionalidades core. |
| Pruebas básicas | Verificación del correcto funcionamiento de los módulos principales, pruebas de integración entre capas y validación de flujos críticos como autenticación y notificaciones. |
| Documentación final | Elaboración de la wiki del proyecto, documentación técnica de la arquitectura, patrones implementados y guía de uso de la aplicación. |

# ⚠️ Riesgos
| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Limitaciones de tiempo del equipo | Alto | Priorizar funcionalidades core sobre las secundarias y distribuir la carga de trabajo equitativamente entre los roles. |
| Dificultades de integración entre frontend y backend | Alto | Definir contratos de API claros desde el inicio y realizar pruebas de integración de forma continua. |
| Curva de aprendizaje con tecnologías nuevas | Medio | Reservar tiempo en las primeras fases para investigación y prototipado antes de la implementación formal. |
| Inconsistencias en la base de datos por cambios tardíos en el modelo | Alto | Versionar los cambios al esquema y acordar el modelo de datos antes de iniciar la implementación. |
| Baja participación de la comunidad en el foro de reseñas | Medio | Usar datos simulados durante el desarrollo para validar el funcionamiento sin depender de usuarios reales. |
| Fallos en el sistema de notificaciones por zonas horarias o configuraciones del dispositivo | Medio | Estandarizar el manejo de fechas en el backend y realizar pruebas en distintos entornos. |

# 💭 Supuestos
| Supuesto | Justificación |
|----------|---------------|
| Uso de datos simulados para pruebas | No se depende de usuarios reales durante el desarrollo, lo que permite avanzar en validación sin necesidad de una base de usuarios activa. |
| Acceso constante a internet | La aplicación es una WebApp que requiere conexión para funcionar; no se contempla soporte offline en esta versión. |
| Usuarios con conocimientos básicos de aplicaciones digitales | El diseño de la interfaz asume que los usuarios pueden navegar formularios, calendarios y notificaciones sin necesidad de capacitación previa. |
| Los datos académicos ingresados son responsabilidad del usuario | StudyHub no se conecta a sistemas institucionales; la información de asignaturas, notas y tareas es ingresada manualmente. |
| Un usuario representa a un único estudiante | No se contempla el uso compartido de cuentas ni perfiles institucionales en esta versión. |