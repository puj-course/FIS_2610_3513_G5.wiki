### HU-19: Gestión del horario académico del estudiante

**Descripción**:  
Como estudiante, quiero visualizar mi horario semanal organizado automáticamente a partir de mis asignaturas, para entender fácilmente mis clases sin tener que reconstruir manualmente los bloques de tiempo.

#### Patrones utilizados:
- **Builder**: Se utilizó para crear objetos `HorarioDTO` de manera flexible, permitiendo construir y modificar los horarios sin necesidad de usar constructores grandes o setters.
- **Facade**: Este patrón facilitó el acceso a la lógica de horarios y asignaturas mediante una interfaz simplificada, evitando que los estudiantes tuvieran que interactuar con las clases subyacentes de forma directa.
- **Observer**: Se implementó para notificar los cambios en los datos del horario, actualizando la vista (interfaz de usuario) automáticamente cuando se realizaban cambios.

#### Implementación:
- **Builder**: Se implementó un `HorarioBuilder` que permitió la creación de objetos `HorarioDTO` paso a paso, sin depender de un constructor complejo.
- **Facade**: Se utilizó un `HorarioFacade` para encapsular la complejidad de interactuar con los servicios de asignaturas y horarios, brindando una API más sencilla y limpia para el resto del sistema.
- **Observer**: La lógica de actualización automática del calendario fue gestionada mediante un sujeto **Observer** (en **`c.js`**) que notificaba a los componentes suscritos (como el renderizador de la interfaz) sobre los cambios en los datos de horario.

#### Criterios de Aceptación:
- El horario se genera automáticamente al cargar la página.
- El estudiante puede ver sus asignaturas de manera clara y ordenada.
- Se utiliza un **HorarioDTO** para almacenar y mostrar los datos del horario.


### HU-20: Notificaciones inteligentes de tareas

**Descripción**:  
Como estudiante, quiero recibir notificaciones inteligentes sobre mis tareas (pendientes, próximas a vencer y vencidas), para organizar mejor mi tiempo y no olvidar entregas importantes.

#### Patrones utilizados:
- **Strategy**: Se usó para clasificar las tareas según su estado (pendiente, próxima a vencer, vencida).
- **Decorator**: Se utilizó para modificar dinámicamente la representación visual de las tareas según su estado.

#### Implementación:
- **Strategy**: Se encapsuló la lógica del estado de las tareas en una interfaz común, permitiendo distintas estrategias para las tareas.
- **Decorator**: Se extendió la visualización de las tareas, mostrando un ícono o color diferente dependiendo de su estado (por ejemplo, "🔴 VENCIDA").

#### Criterios de Aceptación:
- Las tareas se clasifican en diferentes categorías según su estado (pendientes, próximas a vencer, vencidas).
- El estudiante recibe notificaciones basadas en el estado y la proximidad de vencimiento de sus tareas.
- Se utiliza el patrón **Strategy** para seleccionar el comportamiento adecuado de la notificación según el tipo de tarea.
- Se utiliza el patrón **Decorator** para enriquecer las notificaciones con detalles adicionales.

