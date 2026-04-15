## Patrones de Diseño Implementados

### Builder (Creacional)

Usado para crear objetos `HorarioDTO` de manera flexible.

#### Justificación:
Este patrón permite construir objetos `HorarioDTO` sin necesidad de usar constructores grandes o setters.

#### Implementación:
El patrón Builder se implementó en `HorarioBuilder.java`.

### Facade (Estructural)

Se usó el patrón Facade para simplificar el acceso a los servicios de horarios y asignaturas.

#### Justificación:
Encapsuló las operaciones complejas en una única interfaz de acceso, facilitando el uso del sistema.

#### Implementación:
El patrón Facade se implementó en `HorarioFacade.java`.

### Observer (Comportamental)

Se utilizó el patrón Observer para notificar cambios en los datos del horario a los componentes suscritos, como el renderizador de la interfaz de usuario.

### Justificación:

Este patrón permitió desacoplar la lógica de notificación y actualización entre los datos y la vista, haciendo el sistema más flexible y modular.


### Implementación:

El patrón Observer se implementó en c.js, donde el sujeto notifica a los observadores (como el renderizador) sobre cambios en los datos de horario.

### Strategy (Comportamental)

Se utilizó el patrón Strategy para manejar la lógica de notificación inteligente de tareas, permitiendo cambiar dinámicamente el comportamiento de las notificaciones según el tipo de tarea.

### Justifiación:

Este patrón permitió tener diferentes estrategias de notificación (por ejemplo, para tareas vencidas, próximas o pendientes) sin necesidad de modificar la clase que las utiliza.

### Implementación:

El patrón Strategy se implementó en TareaNotificationStrategy.java.

### Decorator (Estructural)

Se utilizó el patrón Decorator para agregar funcionalidades adicionales a las notificaciones, permitiendo que las notificaciones puedan ser enriquecidas con más detalles sin modificar la lógica central.

### Justificación:

Este patrón permitió añadir comportamientos adicionales a las notificaciones de tareas, como la inclusión de alertas con información adicional, de forma flexible y extensible.

### Implementación:

El patrón Decorator se implementó en NotificationDecorator.java.

## Diagramas:

![Builder, Facade y Observer](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/Diagramas/Diagramas%20UML%20patrones%20GoF/Horario%20Builder,%20facade%20y%20Observer.png)

![Strategy y Decorator](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/Diagramas/Diagramas%20UML%20patrones%20GoF/Strategy-decorator.png)

