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

# 🪄 Automatización
etc etc 

# 🔏 Seguridad y autenticación

**Encriptación de contraseñas:** Las contraseñas nunca se almacenan en texto plano. `UsuarioService` delega el hash en `BCryptEncryptionStrategy` a través de la interfaz `PasswordEncryptionStrategy`, lo que permite cambiar el algoritmo de encriptación en el futuro sin modificar el servicio.

**Manejo de sesiones:** El sistema utiliza la entidad `SesionInvalidada` para registrar sesiones cerradas explícitamente. En cada petición autenticada, `AuthService` verifica que la sesión del usuario no figure en este registro, previniendo el uso de tokens después de un cierre de sesión.

**Fachada de autenticación:** `AuthFacade` actúa como punto de entrada único para todo el flujo de login y validación, desacoplando los controladores de la lógica interna de autenticación.