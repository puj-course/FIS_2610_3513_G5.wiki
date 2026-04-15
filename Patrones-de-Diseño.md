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


## Diagrama:

![Builder, Facade y Observer](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/Diagramas/Diagramas%20UML%20patrones%20GoF/Horario%20Builder,%20facade%20y%20Observer.png)
