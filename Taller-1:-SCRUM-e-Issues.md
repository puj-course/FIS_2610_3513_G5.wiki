En este apartado se presentaran las evidencias de los issues realizados con los procesos de cada uno. 

## Crear Product Backlog inicial del MVP 

Se establecieron los casos de uso o las historias de usuario a tener en cuenta que son: 

**Añadir asignaturas**
* Como estudiante quiero registrar mis materias manualmente para visualizar mi semestre organizado.
* **Prioridad:** Alta.

**Calendario general**
* Como estudiante quiero visualizar todas mis actividades académicas en un calendario unificado para gestionar mejor mi tiempo.
* **Prioridad:** Media.

**Notificaciones**
* Como estudiante quiero recibir notificaciones personalizadas sobre mis actividades académicas para no olvidar entregas o eventos importantes.  
* **Prioridad:** Media.

**Horario Semanal**
* Como estudiante quiero tener un horario de fácil acceso en donde pueda ver las clases que tengo a la semana**
* **Prioridad:** Alta.

## Documentación funcional del MVP 

**Añadir asignaturas**
* En esta funcionalidad el estudiante debe ingresar las materias que inscribió en el semestre
* El estudiante debe ingresar las asignaturas de manera manual, el programa debe verificar que no existan duplicados de las materias. 
* Las asignaturas que se ingresen se guardan en una base de datos por ID.
> Se debe tener un ID por materia para rectificar que no existan duplicados, tanto por nombre como por ID. Por lo tanto el usuario debe ingresar: El nombre de la asignatura, el ID de la asignatura, los créditos, el lugar de la clase y el horario.

**Calendario general**
* Tener un calendario en donde se puedan visualizar todas las actividades o tareas pendientes del estudiante, de todas las asignaturas.
* El estudiante ingresa las actividades pendientes que necesitan un recordatorio, en donde se deben etiquetar por prioridad para que la función de notificaciones actúe acorde. 
* Por materia el usuario puede asignar colores para que se pueda visualizar mejor de qué asignatura es cada evento. 
* El usuario puede filtrar las actividades que tiene pendiente por materia. 

**Notificaciones**
* Las notificaciones se pueden personalizar para cuándo el usuario desee recibirlas, sin embargo se va a sugerir por *default* dependiendo de la prioridad. 
* En el apartado de notificaciones el usuario no debe ingresar datos, solo debe personalizar, puesto que este apartado obtendrá la información tanto del calendario como del horario de clase para su funcionalidad.
> El usuario puede escoger la opción de notificación para su horario, es decir que el programa le avisará cuándo tiene clase y en dónde. 

**Horario Semanal**
* En el programa el usuario podrá observar las clases que tiene semanalmente de todas las asignaturas con el las horas y el lugar. 
* Cuando el estudiante ingrese en el apartado de *Añadir asignatura*, se actualizará el calendario con la clase y el lugar. 
* El sistema relacionará los datos que ingrese el usuario en el apartado de *Añadir asignaturas* para enlazarlo igualmente con el apartado de notificaciones, como se mencionó con anterioridad.
> El sistema debe verificar que no existan cruces al momento de ingresar las horas de clase, en dado caso, el sistema emitirá una alerta al usuario. 

## Marco SCRUM del proyecto - Issue #2
### Duración de los Sprints ###
* Duración: 1 semana
* Inicio: Lunes
* Cierre: Domingo
* Meta: Cada Sprint debe producir un incremento funcional del MVP

### Eventos SCRUM ###
**Sprint Planning**
* Se realiza al inicio de cada sprint
* Participa todo el equipo
* Se seleccionan historias priorizadas del Product Backlog
* Se define el sprint goal
* El Sprint Planner descompone las historias priorizadas en tareas

**Daily Scrum**
* Duración máxima: 20 minutos
* Cada miembro responde:
  * ¿Qué hice ayer?
  * ¿Qué haré hoy?
  * ¿Tengo algún impedimento?
* Objetivo: Detectar bloqueos para ser resueltos rápidamente

**Sprint Review**
* Se realiza al final del sprint (domingo)
* Se presenta el incremento desarrollado
* El Product Owner valida funcionalidades
* Objetivo: Obtener retroalimentación

**Sprint Retrospective**
* Se realiza después del Sprint Review
* Se analiza:
  * Qué salió bien
  * Qué se puede mejorar
  * Acciones para el siguiente sprint

### Roles y responsabilidades ###

**SCRUM Master – Sarah Barrero**
* Asegura que el SCRUM se cumpla correctamente
* Elimina impedimentos
* Facilita reuniones

**Product Owner – Valeria Gómez**
* Define y prioriza el Product Backlog
* Acepta o rechaza incrementos

**Sprint Planner – Manuel Movilla**
* Descompone las historias de usuario (HU) en tareas
* Define criterios de aceptación
* Organiza el Sprint Backlog
* Asegura coherencia entre el backlog y las issues

**Configuration Manager – Matías Mendoza**
* Administra el repositorio
* Controla versiones y ramas
* Supervisa la integración del código

**Developer – Federico Mejía**
* Implementa funcionalidades
* Diseña arquitectura y pantallas
* Cumple tareas asignadas

**Quality Assurer – Valeria Gómez**
* Verifica criterios de aceptación
* Valida la calidad del incremento
* Reporta defectos

### Definition of Done (DoD) ###

Una historia de usuario se considera terminada cuando:
* Cumple todos los criterios de aceptación
* Está documentada
* Fue revisada por la QA
* Está integrada en la rama `main`
* No presenta errores críticos

### Reglas de trabajo ###
* No se agregan historias de usuario ni tareas durante un sprint
* Todo trabajo debe estar reflejado en un issue
* No se cierra un issue si no cumple criterios de aceptación
* Las decisiones se registran en el repositorio

## Arquitectura global del sistema

**cliente (frontend)**

aplicación visible para el usuario:
* web app o móvil /l
* dashboard académico
* calendario unificado 
* gestion de materias 
* notificaciones  

 ## Backend (API central)

**El cerebro:**

* Gestión de usuarios 
* Lógica académica 
* Procesamiento  de eventos 
* Integració con servicios  externos 

 ## Bases de datos

**Datos academicos**

* Materias
* Actividades 
* Notificaciones 
* Usuarios
* Reseñas (post-MVP)

## Servicos externos

**(simulados inicialmente)**

* Correos institucionales 
* Calendarios externos 
* Plataformas académicas

 ## Nivel organizacional del producto

university-centralized-app/
│


├── app-client/


├── api-server/


├── database/


├── integrations/


├── analytics/


├── docs/


├── design/


├── infrastructure/


└── research/

## Cliente( Frontend Completo)

app-client/
│


├── dashboard/


├── calendario/


├── materias/


├── notificaciones/


├── perfil/


├── settings/


└── ui-components/

**Modulos**

* Gestion académica
* Calendario
* ALertas
* Visualización Progreso


## Backend completo

api-server/
│
├── auth/


├── academic-management/


├── calendar-service/


├── notification-service/


├── review-service/


├── integration-layer/


└── api-gateway/

**Especialmente importante**

* Académica managment

* Materias

* Notas

* Seguimiento académico

* Integration láser

* Simulación de correos 

* Datos académicos externos

## Base de dato completa

database/
│


├── schemas/


├── migrations/


├── seeds/


├── backups/


└── diagrams/

**Entidades principales **
* Usuario 
* Materia 
* Actividad académica 
* Notificación
* Reseña
* Integración externa

## Integraciones

integrations/
│


├── email-simulation/


├── calendar-simulation/


├── academic-platform-mock/


└── api-connectors/


*Importante porque no podemos integrar sistemas, solo simularlos.

## Analítica futura

analytics/
│


├── academic-progress/


├── engagement/


└── recommendation-engine/


* post MVP alineado con la evolución

## Documentacion

docs/
│


├── requisitos/


├── backlog/


├── arquitectura/


├── casos-uso/


├── decisiones-tecnicas/


├── sprint-reports/


└── manual-usuario/

## Diseño

design/
│


├── wireframes/


├── prototypes/


├── user-flows/


└── design-system/


## Infraestructura futura

infrastructure/
│


├── docker/


├── ci-cd/


├── deployment/


└── monitoring/


## Investigación

/ análisis
research/
│


├── benchmarks/


├── competitor-analysis/


└── feasibility-studies/

## **Mockup inicial de StudyHub**


<img width="1919" height="916" alt="image" src="https://github.com/user-attachments/assets/b3d6af04-aacd-4d17-85bb-97c9a996416a" />


Vista del dashboard principal de la plataforma. La interfaz unifica en una sola pantalla el perfil del estudiante, la gestión de materias con su progreso, notificaciones académicas, horario semanal y calendario general, permitiendo al usuario centralizar todas sus herramientas universitarias en un solo lugar.

## **Herramientas usadas en el diseño del mockup**

<div style="text-align: justify; text-justify: inter-word;"> 

Para la construcción del mockup inicial de StudyHub se utilizaron dos herramientas principales. Figma fue empleada como herramienta de diseño colaborativo para la conceptualización visual de la interfaz, permitiendo al equipo iterar rápidamente sobre la disposición de los componentes (perfil, materias, horario, calendario y notificaciones), definir la paleta de colores (blanco y azul) y establecer la estructura general del dashboard. Posteriormente, se utilizó HTML y CSS para trasladar el diseño a un formato visual navegable, replicando fielmente la maqueta de Figma y sirviendo como referencia visual para futuras etapas de desarrollo.

<div style="text-align: justify; text-justify: inter-word;"> 


 






















