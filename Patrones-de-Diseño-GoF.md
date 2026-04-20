# 👤 Historias de Usuario a las que se Aplicaron los Patrones
## HU-22: Gestión del horario académico del estudiante

**Descripción**:  
Como estudiante, quiero visualizar mi horario semanal organizado automáticamente a partir de mis asignaturas, para entender fácilmente mis clases sin tener que reconstruir manualmente los bloques de tiempo.

**Patrones utilizados:**
- **Builder**: Se utilizó para crear objetos `HorarioDTO` de manera flexible, permitiendo construir y modificar los horarios sin necesidad de usar constructores grandes o setters.
- **Facade**: Este patrón facilitó el acceso a la lógica de horarios y asignaturas mediante una interfaz simplificada, evitando que los estudiantes tuvieran que interactuar con las clases subyacentes de forma directa.
- **Observer**: Se implementó para notificar los cambios en los datos del horario, actualizando la vista (interfaz de usuario) automáticamente cuando se realizaban cambios.

**Implementación:**
- **Builder**: Se implementó un `HorarioBuilder` que permitió la creación de objetos `HorarioDTO` paso a paso, sin depender de un constructor complejo.
- **Facade**: Se utilizó un `HorarioFacade` para encapsular la complejidad de interactuar con los servicios de asignaturas y horarios, brindando una API más sencilla y limpia para el resto del sistema.
- **Observer**: La lógica de actualización automática del calendario fue gestionada mediante un sujeto **Observer** (en **`c.js`**) que notificaba a los componentes suscritos (como el renderizador de la interfaz) sobre los cambios en los datos de horario.

**Criterios de Aceptación:**
- El horario se genera automáticamente al cargar la página.
- El estudiante puede ver sus asignaturas de manera clara y ordenada.
- Se utiliza un **HorarioDTO** para almacenar y mostrar los datos del horario.


## HU-23: Notificaciones inteligentes de tareas

**Descripción**:  
Como estudiante, quiero recibir notificaciones inteligentes sobre mis tareas (pendientes, próximas a vencer y vencidas), para organizar mejor mi tiempo y no olvidar entregas importantes.

**Patrones utilizados:**
- **Strategy**: Se usó para clasificar las tareas según su estado (pendiente, próxima a vencer, vencida).
- **Decorator**: Se utilizó para modificar dinámicamente la representación visual de las tareas según su estado.

**Implementación:**
- **Strategy**: Se encapsuló la lógica del estado de las tareas en una interfaz común, permitiendo distintas estrategias para las tareas.
- **Decorator**: Se extendió la visualización de las tareas, mostrando un ícono o color diferente dependiendo de su estado (por ejemplo, "🔴 VENCIDA").

**Criterios de Aceptación:**
- Las tareas se clasifican en diferentes categorías según su estado (pendientes, próximas a vencer, vencidas).
- El estudiante recibe notificaciones basadas en el estado y la proximidad de vencimiento de sus tareas.
- Se utiliza el patrón **Strategy** para seleccionar el comportamiento adecuado de la notificación según el tipo de tarea.
- Se utiliza el patrón **Decorator** para enriquecer las notificaciones con detalles adicionales.

***

# 🏗️ Patrones Creacionales

## Builder — UsuarioBuilder
**Descripción:**
Permite construir objetos complejos paso a paso, separando la construcción del objeto de su representación final.

**Justificación:**
Se añadió porque crear un Usuario requiere validar y asignar múltiples campos obligatorios. Sin el Builder, esa lógica de validación estaría dispersa o dependería de constructores con muchos parámetros, lo que es propenso a errores.

**Implementación:**
La clase UsuarioBuilder en com.studyhub.model encadena métodos como nombre(), correo(), password(), etc., y al final build() valida que ningún campo esté vacío antes de crear el Usuario. Es usado por AuthFacade en el método registrar().

## Builder — HorarioBuilder
**Descripción:**
Construye, de igual manera, objetos paso a paso.

**Justificación:**
Se añadió para construir objetos horarioDTO de forma controlada y legible, asignando cada campo del horario (asignatura, día, franja, aula, profesor) de manera encadenada.

**Implementación:**
La clase HorarioBuilder en com.studyhub.service.builder encadena métodos como conAsignatura(), enDia(), conFranja(), etc., y finaliza con build() que retorna el horarioDTO.

# 🧱 Patrones Estructurales

## Facade — AuthFacade

**Descripción:**
Proporciona una interfaz simplificada a un conjunto de interfaces más complejas dentro de un subsistema.

**Justificación:**
Se añadió para simplificar las operaciones de autenticación, ocultando la complejidad de coordinar UsuarioBuilder, UsuarioService y el manejo de errores detrás de dos métodos simples: registrar() y login().

**Implementación:**
La clase AuthFacade en com.studyhub.service.facade recibe un RegistroRequest o LoginRequest y se encarga internamente de construir el usuario con UsuarioBuilder, delegarlo a UsuarioService y retornar un AuthResponse estandarizado.

## Facade — horarioFacade

**Descripción:**
Igual que el anterior, simplifica el acceso a un subsistema complejo.

**Justificación:**
Se añadió para unificar en un solo método la consulta del horario completo de un usuario, coordinando internamente AsignaturaService y HorarioRepository sin que el controlador tenga que conocer esa lógica.

**Implementación:**
La clase horarioFacade en com.studyhub.service.facade recibe un userId, obtiene las asignaturas mediante AsignaturaService y las transforma a horarioDTO mediante HorarioRepository.

## Decorator — TareaDecorator

**Descripción:**
Añade responsabilidades adicionales a un objeto dinámicamente, envolviendo el objeto original sin modificar su clase.

**Justificación:**
Se añadió para enriquecer la representación visual de una Tarea según su estado, añadiendo emojis indicadores sin modificar la entidad Tarea directamente. Así la lógica de presentación queda separada del dominio.

**Implementación:**
En com.studyhub.service.decorator. La interfaz TareaBase define el método mostrar(). TareaSimple envuelve una Tarea y retorna su título. TareaDecorator es la clase abstracta que contiene una referencia a TareaBase. TareaProximaDecorator añade el emoji "🟡" y TareaVencidaDecorator añade el emoji "🔴". Es orquestado por TareaNotificacionService en el método procesarTarea().

# 🧠 Patrones Comportamentales

## Observer — HorarioDataSubject

**Descripción:**
Define una dependencia uno a muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes son notificados y actualizados automáticamente.

**Justificación:**
Se añadió para que cuando los datos del horario cambien o se carguen desde el backend, todos los componentes visuales del frontend que dependen de esos datos se actualicen automáticamente sin necesidad de que estén acoplados directamente entre sí. Así la carga de datos queda separada del renderizado.

**Implementación:**
En horarioObserver.js en el frontend. HorarioDataSubject actúa como el sujeto observable, manteniendo una lista de observadores en observers[] y exponiendo dos métodos: subscribe() para registrar observadores y notify() para notificarlos a todos cuando llegan datos nuevos. GridRenderer actúa como el observador concreto, con su método update() que recibe los datos y dibuja los bloques del horario. La suscripción se hace con HorarioDataSubject.subscribe(GridRenderer.update), lo que significa que cada vez que se llame notify() con datos nuevos, GridRenderer los procesará automáticamente.

## Strategy — EstadoStrategy

**Descripción:**
Define una familia de algoritmos intercambiables encapsulados en clases separadas, permitiendo variar el algoritmo usado en tiempo de ejecución.

**Justificación:**
Se añadió para determinar el estado de una tarea (vencida, próxima o pendiente) sin usar cadenas de if-else en el servicio. Cada regla de negocio queda aislada en su propia clase, facilitando añadir nuevos estados sin modificar el código existente.

**Implementación:**
En com.studyhub.service.strategy. La interfaz EstadoStrategy define aplica() y getEstado(). Las tres implementaciones son EstadoVencidaStrategy, EstadoProximaStrategy y EstadoPendienteStrategy. EstadoTareaService tiene una lista de estrategias y las recorre hasta encontrar la que aplica para una tarea dada.

## Strategy — PasswordEncryptionStrategy

**Descripción:**
Igual que el anterior, encapsula un algoritmo de encriptación intercambiable.

**Justificación:**
Se añadió para desacoplar la lógica de encriptación de contraseñas del servicio de usuario. Si en el futuro se quisiera cambiar BCrypt por otro algoritmo, solo habría que crear una nueva implementación sin tocar UsuarioService.

**Implementación:**
En com.studyhub.service.strategy. La interfaz PasswordEncryptionStrategy define encrypt() y matches(). La única implementación actual es BCryptEncryptionStrategy, que usa BCryptPasswordEncoder de Spring Security. Es inyectada en UsuarioService mediante el constructor.