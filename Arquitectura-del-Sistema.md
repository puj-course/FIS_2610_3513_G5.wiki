> Para más información sobre los diagramas del sistema, dirigirse a la página [Diagramas del Sistema](Diagramas-del-Sistema); y para más información sobre los patrones de diseño utilizados, dirigirse a la página [Patrones de Diseño GoF](Patrones-de-Diseño-GoF)

# 🛠️ Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Frontend | HTML / CSS / JavaScript |
| Backend | Java / Spring Boot |
| Base de datos | H2 (Local) |
| Control de versiones | Git / GitHub |
| Gestor de dependencias | Maven |

# 🗂️ Estructura del proyecto

| Paquete | Responsabilidad |
|---------|-----------------|
| `model` | Entidades del dominio y su mapeo a la base de datos. |
| `service` | Lógica de negocio, patrones de diseño y reglas de la aplicación. |
| `controller` | Exposición de endpoints REST y manejo de peticiones HTTP. |
| `repository` | Acceso y consulta a la base de datos mediante JPA. |

# 🏛️ Decisiones de arquitectura

| Decisión | Justificación |
|----------|---------------|
| Arquitectura por capas (model / service / controller / repository) | Separar responsabilidades facilita el mantenimiento, las pruebas y la escalabilidad del sistema. |
| Patrón Facade para autenticación y horario | Simplifica operaciones que involucran múltiples servicios, evitando que los controladores dependan directamente de cada uno. |
| Patrón Strategy para estados de tarea | Permite agregar o modificar comportamientos de clasificación de tareas sin alterar la lógica central. |
| Patrón Decorator para representación de tareas | Enriquece la presentación de una tarea según su estado sin modificar la entidad original. |
| Encriptación de contraseñas con BCrypt | Es un estándar de la industria para el hash seguro de contraseñas, con soporte nativo en Spring Security. |

# 🔄 Flujos principales del sistema

## Flujo de autenticación
1. El usuario ingresa sus credenciales en el frontend.
2. El controlador recibe la petición y delega en `AuthFacade`.
3. `AuthFacade` coordina `AuthService` y `UsuarioService` para validar las credenciales.
4. `UsuarioService` verifica la contraseña usando `PasswordEncryptionStrategy` (BCrypt).
5. `AuthService` comprueba que la sesión no esté invalidada consultando `SesionInvalidada`.
6. Si todo es válido, se genera el token de sesión y se retorna al cliente.

## Flujo de creación de tarea y notificación
1. El usuario crea una tarea asociada a una asignatura desde el frontend.
2. El controlador delega en `TareaService`, que persiste la tarea con su fecha límite.
3. `EstadoTareaService` evalúa el estado inicial de la tarea usando `EstadoStrategy`.
4. `TareaNotificacionService` programa una notificación basada en la fecha límite asignada.
5. Cuando la fecha se aproxima, el sistema dispara la notificación al usuario.

# 🪄 Pipelines de CI/CD y automatización

## Integración continua (CI)

### Pipeline de build y empaquetado

**Herramienta:** GitHub Actions

**Descripción:**
Pipeline encargado de compilar y empaquetar el back-end de StudyHub en un archivo `.jar` cada vez que se sube código a las ramas principales. Garantiza que el proyecto compila correctamente antes de ser integrado o desplegado.

**Disparador:**
Se ejecuta automáticamente al hacer push o abrir un pull request hacia las ramas `main` o `feature-pipelines`.

**Ramas:** `main`, `feature-pipelines`

**Pasos:**
1. Se hace checkout del repositorio.
2. Se configura JDK 17 con caché de Maven para optimizar tiempos de ejecución.
3. Se compila y empaqueta el back-end ejecutando `mvn package` sobre el `pom.xml` del proyecto.
4. El archivo `.jar` generado se sube como artefacto de GitHub Actions bajo el nombre `studyhub-backend-jar`.

**Artefactos generados:**
- `studyhub-backend-jar` — archivo `.jar` del back-end, disponible para descarga desde la pestaña Actions del repositorio.

## Despliegue continuo (CD)

### Pipeline de despliegue en Render

**Herramienta:** GitHub Actions + Render + Telegram

**Descripción:**
Pipeline encargado de automatizar el despliegue de StudyHub en Render y verificar que el servidor quede operativo tras cada despliegue. Notifica al equipo por Telegram tanto si el despliegue fue exitoso como si falló.

**Disparador:**
Se ejecuta automáticamente al hacer push a `main` o `develop`. También puede lanzarse manualmente desde la pestaña Actions del repositorio.

**Ramas:** `main`, `develop`

**Pasos:**
1. Se dispara el deploy en Render mediante un webhook configurado como secret.
2. Se espera 60 segundos para que Render inicie el proceso de arranque.
3. Se realizan hasta 10 intentos de healthcheck cada 30 segundos consultando el endpoint `/actuator/health` del servidor.
4. Si el servidor responde correctamente, el healthcheck se marca como exitoso.
5. Si el servidor no responde tras los 10 intentos, el pipeline falla y se detiene.
6. Se envía una notificación a Telegram informando el resultado: éxito o fallo.

**Secrets requeridos:**
- `RENDER_DEPLOY_HOOK_URL` — URL del webhook de Render para disparar el despliegue.
- `RENDER_SERVICE_URL` — URL del servicio desplegado en Render para el healthcheck.
- `TELEGRAM_TOKEN` — token del bot de Telegram para enviar notificaciones.
- `TELEGRAM_CHAT_ID` — ID del chat de Telegram donde se envían las notificaciones.

## Automatización de gestión de proyecto

### Pipeline de generación de historias de usuario con IA

**Herramienta:** GitHub Actions + Google Gemini API

**Descripción:**
Pipeline encargado de generar historias de usuario automáticamente usando inteligencia artificial. Cuando se detectan nuevas entradas en el archivo `docs/historias.txt`, el pipeline las procesa con el modelo Gemini de Google y crea los issues correspondientes en el repositorio.

**Disparador:**
Se ejecuta automáticamente al hacer push a `main` cuando hay cambios en el archivo `docs/historias.txt`. También puede lanzarse manualmente desde la pestaña Actions del repositorio.

**Ramas:** `main`

**Pasos:**
1. Se hace checkout del repositorio.
2. Se configura Python 3.10 y se instalan las dependencias necesarias.
3. Se ejecuta el script `generate_hu.py`, que lee el contenido de `docs/historias.txt`, lo procesa usando la API de Gemini y crea los issues de historias de usuario en el repositorio.
4. Opcionalmente, el archivo `docs/historias.txt` puede ser limpiado automáticamente para evitar reprocesar las mismas entradas en ejecuciones futuras.

**Secrets requeridos:**
- `GEMINI_API_KEY` — clave de autenticación para la API de Google Gemini.
- `GITHUB_TOKEN` — token generado automáticamente por GitHub Actions para crear issues en el repositorio.

### Pipeline de reporte de sprint

**Herramienta:** GitHub Actions

**Descripción:**
Pipeline encargado de generar automáticamente un reporte del sprint al finalizar cada semana. El reporte se publica como un issue en el repositorio de GitHub y consolida la información más relevante sobre el trabajo realizado durante el sprint.

**Disparador:**
Se ejecuta automáticamente todos los sábados a medianoche (hora Colombia) mediante un scheduled trigger. También puede lanzarse manualmente desde la pestaña Actions del repositorio.

**Ramas:** Rama por defecto del repositorio (`main`)

**Pasos:**
1. Se hace checkout del repositorio con historial completo de commits.
2. Se configura JDK 17 y se ejecuta el build con Maven, corriendo todas las pruebas del proyecto.
3. Se extraen los resultados de las pruebas: total, pasadas, fallidas y omitidas.
4. Se recopilan los commits del período (últimos 6 días): cantidad total, autores y detalle de cada commit.
5. Se consultan via GitHub API los issues cerrados durante el sprint.
6. Se construye el reporte en formato markdown con toda la información recopilada.
7. El reporte se publica como un issue en el repositorio con el label `sprint-report`.
8. Se guardan los artefactos del reporte (commits, issues, output de Maven) por 30 días.

**Contenido del reporte:**
- Estado del build y rama
- Resultados de pruebas unitarias
- Commits realizados por cada miembro del equipo durante el sprint
- Issues cerrados en el período con sus labels y responsables

# 🔏 Seguridad y autenticación

**Encriptación de contraseñas:** Las contraseñas nunca se almacenan en texto plano. `UsuarioService` delega el hash en `BCryptEncryptionStrategy` a través de la interfaz `PasswordEncryptionStrategy`, lo que permite cambiar el algoritmo de encriptación en el futuro sin modificar el servicio.

**Manejo de sesiones:** El sistema utiliza la entidad `SesionInvalidada` para registrar sesiones cerradas explícitamente. En cada petición autenticada, `AuthService` verifica que la sesión del usuario no figure en este registro, previniendo el uso de tokens después de un cierre de sesión.

**Fachada de autenticación:** `AuthFacade` actúa como punto de entrada único para todo el flujo de login y validación, desacoplando los controladores de la lógica interna de autenticación.