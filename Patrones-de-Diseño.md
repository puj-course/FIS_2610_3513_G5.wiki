## 6. Patrones de Diseño Implementados

### Builder (Creacional)

Usado para crear objetos `HorarioDTO` de manera flexible.

#### Justificación:
Este patrón permite construir objetos `HorarioDTO` sin necesidad de usar constructores grandes o setters.

#### Implementación:
El patrón Builder se implementó en `HorarioBuilder.java`.

![Diagrama Builder](./Diagramas/Diagrama de clases_Tarea.png)

### Facade (Estructural)

Se usó el patrón Facade para simplificar el acceso a los servicios de horarios y asignaturas.

#### Justificación:
Encapsuló las operaciones complejas en una única interfaz de acceso, facilitando el uso del sistema.

#### Implementación:
El patrón Facade se implementó en `HorarioFacade.java`.

![Diagrama Facade](./Diagramas/Diagrama UML patrones GoF.png)