# 📋 Requisitos del Sistema
## Requisitos funcionales

* RF1: El sistema permitirá al usuario registrar y gestionar sus materias.
* RF2: El sistema mostrará un calendario académico unificado.
* RF3: El sistema permitirá calcular el promedio y progreso de una materia.
* RF4: El sistema enviará notificaciones sobre tareas o eventos próximos.
* RF5: El sistema permitirá realizar y visualizar reseñas de profesores.

## Requisitos no funcionales

* Usabilidad: interfaz simple e intuitiva.
* Rendimiento: respuesta rápida ante consultas comunes.
* Seguridad: protección de datos personales del usuario.
* Escalabilidad: posibilidad de agregar nuevas integraciones en el futuro.

# 👤 Historias de Usuario

## HU-05: Envío de las materias al back-end

**Card:** Yo, como administrador, quiero que el sistema reciba las materias registradas en el formulario HTML y las envíe al back-end, para poder almacenarlas y procesarlas en el servidor para su posterior uso.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Definición inicial del back-end y envío de las materias registradas en el HTML. |
| **Criterios de aceptación** | - La estructura asignatura está debidamente creada en Spring Boot. |
| | - El HTML se comunica de manera apropiada con el back-end. |
| **DoD** | 1. El formulario de asignaturas en el front-end está debidamente configurado para enviar los datos al back-end. |
| | 2. El back-end recibe los datos del formulario a través del endpoint y responde con éxito. |
| | 3. Se realizan los protocolos de prueba para la integración entre el front-end y el back-end y se verifica que los datos se reciban correctamente. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Crear entidad Asignatura | Crear la clase entidad `Asignatura` en Spring Boot con sus atributos, getters, setters y anotación `@Entity`. |
| Crear repositorio | Implementar `AsignaturaRepository` para gestionar las operaciones CRUD de la entidad mediante Spring Data JPA. |
| Crear el controlador | Crear `AsignaturaController` con un endpoint POST `/asignaturas` para recibir los datos del front-end. |
| Enviar los datos desde el HTML | Configurar el formulario para realizar una solicitud POST con los datos en formato JSON al back-end. |
| Protocolos de prueba | Verificar que los datos enviados desde el formulario HTML lleguen correctamente al back-end. |

---

## HU-06: Crear y ver una tarea

**Card:** Yo, como usuario, quiero registrar una tarea asociada a una asignatura y acceder a una lista de mis tareas activas, para poder hacerle seguimiento desde la aplicación.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación del formulario de registro de tareas y la vista de tareas activas asociadas a cada asignatura. |
| **Criterios de aceptación** | - El sistema debe permitir al usuario registrar una tarea desde el formulario correspondiente. |
| | - El sistema debe tener una vista donde se muestre la lista de tareas relacionadas a cada asignatura. |
| | - La tarea debe estar asociada a una asignatura existente en el sistema. |
| | - El formulario debe permitir ingresar al menos nombre, fecha y tipo de tarea. |
| | - Al enviar el formulario, la información debe ser enviada al back-end mediante una solicitud POST en formato JSON. |
| | - El back-end debe recibir correctamente los datos enviados desde el front-end. |
| **DoD** | 1. Se implementa el formulario y el botón en el front-end para registrar una nueva tarea. |
| | 2. Se crea la vista con la lista de tareas. |
| | 3. Se crea el endpoint en el back-end para recibir los datos de la tarea. |
| | 4. Se realiza una prueba manual enviando una tarea desde el formulario. |
| | 5. Se verifica en la consola del back-end que los datos de la tarea fueron recibidos correctamente. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Crear tarea | Crear el formulario en el front-end para registrar una nueva tarea y agregar el botón de acceso en el dashboard. |
| Crear vista "Ver tareas pendientes" | Crear una vista independiente para visualizar todas las tareas pendientes con su asignatura y fecha de vencimiento. |
| Crear clase "Tarea" en el back-end | Crear la clase `Tarea` en el back-end para representar la estructura de una tarea dentro del sistema. |
| Crear el repositorio y el controlador para 'Tarea' | Crear el repositorio y el controlador para la entidad `Tarea`, preparando la estructura para su futura integración con la base de datos. |
| Configurar envío de datos de la tarea al back-end | Configurar el formulario del front-end para enviar los datos de la tarea al back-end mediante una solicitud HTTP POST en formato JSON. |

---

## HU-07: Crear la entidad Nota y sus complementos en el back-end

**Card:** Yo, como administrador, quiero que las notas se almacenen después de ser creadas por el usuario para poder referenciarlas posteriormente.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Creación de la entidad `Nota` y todos sus complementos en el back-end: repositorio, controlador y servicio. |
| **Criterios de aceptación** | 1. Se crea la clase `Nota` con los atributos nombre, calificación, porcentaje y su relación con la asignatura. |
| | 2. Se crea `NotaRepository` para interactuar con la base de datos y realizar operaciones CRUD. |
| | 3. Se crea `NotaController` para exponer las rutas necesarias para agregar, consultar y eliminar notas. |
| | 4. Se crea `NotaService` para manejar la lógica de negocio CRUD relacionada con las notas. |
| | 5. El sistema debe validar que los datos de la nota sean correctos antes de ser guardados. |
| | 6. Después de agregar una nota, el sistema debe recalcular el promedio de la asignatura. |
| **DoD** | 1. La entidad `Nota` está creada correctamente en la base de datos. |
| | 2. El repositorio `NotaRepository` está implementado y probado. |
| | 3. El controlador `NotaController` expone las rutas necesarias y está probado. |
| | 4. El servicio `NotaService` se crea de manera adecuada junto con el nuevo paquete `service`. |
| | 5. La lógica de validación y cálculo de promedio está implementada y funcionando correctamente. |
| | 6. Todas las funcionalidades son probadas y verificadas con pruebas unitarias e integradas. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Crear entidad 'Nota' en el back-end | Definir la entidad `Nota` con sus atributos (nombre, calificación, porcentaje) y su relación con la asignatura. |
| Crear controlador de servicio 'NotaService' | Implementar `NotaService` para manejar la lógica de negocio CRUD sobre las notas. |
| Crear el repositorio NotaRepository | Crear `NotaRepository` para gestionar las notas en la base de datos utilizando Spring Data JPA. |
| Crear el controlador NotaController | Implementar `NotaController` con las rutas necesarias para agregar, consultar y eliminar notas a través de la API. |

---

## HU-08: Añadir y ver calificaciones de una asignatura

**Card:** Yo, como usuario, quiero acceder a y gestionar las notas de una asignatura para poder ver el rendimiento de mis materias y agregar nuevas calificaciones cuando sea necesario.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación de la vista de calificaciones de una asignatura, con funcionalidades para agregar, ver, editar y calcular el promedio de notas. |
| **Criterios de aceptación** | 1. Al seleccionar "Calificaciones" en el menú de una asignatura, el sistema debe mostrar las notas asociadas (nombre, calificación y porcentaje). |
| | 2. El sistema debe calcular y mostrar el promedio de las calificaciones de la asignatura seleccionada. |
| | 3. Si no hay calificaciones registradas, el sistema debe permitir agregar nuevas. |
| | 4. El sistema debe permitir modificar los atributos de una calificación. |
| | 5. El sistema debe manejar errores si la asignatura no existe o no tiene notas registradas. |
| **DoD** | 1. El formulario para agregar una calificación se crea e implementa correctamente. |
| | 2. El usuario puede acceder a una vista con una lista de sus calificaciones y su promedio. |
| | 3. El promedio de notas se calcula correctamente. |
| | 4. El sistema maneja correctamente los errores y muestra mensajes apropiados. |
| | 5. Los cambios son probados y validados. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Crear el formulario para ingresar una calificación | Crear e implementar el formulario para agregar una calificación con sus atributos: nombre, nota y porcentaje. |
| Agregar la opción "Calificaciones" al menú de opciones de una asignatura | Implementar el acceso a la vista de calificaciones de una asignatura desde su menú de opciones. |
| Editar los atributos de una calificación | Implementar la funcionalidad para modificar una calificación después de que esta es creada. |
| Manejo de errores cuando no hay notas registradas | Implementar un mensaje de error cuando la asignatura no tenga notas registradas, con la opción de agregar una nueva. |

---

## HU-09: Calcular promedio de calificaciones por asignatura

**Card:** Yo, como estudiante, quiero calcular el promedio de mis calificaciones por asignatura para conocer mi rendimiento académico en cada materia.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación del cálculo automático del promedio de calificaciones por asignatura, integrado con la consulta de la asignatura. |
| **Criterios de aceptación** | 1. El sistema debe calcular el promedio de todas las calificaciones asociadas a una asignatura. |
| | 2. El promedio debe actualizarse automáticamente al agregar, editar o eliminar calificaciones. |
| | 3. El sistema debe retornar el promedio al consultar una asignatura. |
| | 4. Si no hay calificaciones, el promedio debe ser 0 o null. |
| **DoD** | 1. Se calcula correctamente el promedio. |
| | 2. Funciona con múltiples calificaciones. |
| | 3. No rompe endpoints existentes. |
| | 4. Probado en back-end. |
| **Prioridad** | Media |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Validar que las notas tengan porcentajes válidos | Garantizar que cada nota tenga un porcentaje válido y que la suma de porcentajes por asignatura no exceda el 100%. |
| Implementar lógica para calcular promedio | Crear el método que calcule el promedio de las calificaciones de una asignatura. |
| Crear endpoint para obtener promedio | Exponer un endpoint REST para consultar el promedio de una asignatura. |
| Integrar promedio con asignaturas | Permitir que el promedio se consulte junto con la asignatura. |

---

## HU-10: Editar una calificación en la base de datos

**Card:** Yo, como desarrollador, quiero actualizar los datos de una calificación existente en la base de datos para permitir la corrección de información previamente registrada.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación del método de actualización de calificaciones en el servicio y controlador existentes, con validación de datos y manejo de errores. |
| **Criterios de aceptación** | 1. El sistema debe permitir editar los atributos modificables de una calificación existente (valor, observación, fecha). |
| | 2. El sistema debe verificar que la calificación a editar exista antes de realizar cualquier cambio. |
| | 3. Los datos actualizados deben ser validados antes de ser guardados en la base de datos. |
| | 4. El sistema debe retornar un mensaje de éxito o un error descriptivo según el resultado de la operación. |
| **DoD** | 1. El método de actualización está implementado en `CalificacionService`. |
| | 2. `CalificacionController` expone la ruta PUT/PATCH correspondiente para editar una calificación. |
| | 3. Se valida correctamente que la calificación existe antes de editarla. |
| | 4. La funcionalidad es probada con pruebas unitarias e integradas. |
| **Prioridad** | Media |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Agregar método de actualización en CalificacionService | Implementar la lógica para buscar la calificación por ID, validar los nuevos datos y guardar los cambios. |
| Exponer la ruta de edición en CalificacionController | Agregar el endpoint PUT/PATCH `/calificaciones/{id}` para recibir los datos actualizados y llamar al servicio. |
| Crear pruebas unitarias para la edición | Validar los casos: edición exitosa, calificación no encontrada y datos inválidos. |

---

## HU-11: Crear la entidad Usuario y su controlador en la base de datos

**Card:** Yo, como administrador, quiero que la entidad Usuario esté correctamente definida en el back-end con su repositorio, servicio y controlador, para poder gestionar el registro y administración de usuarios en el sistema.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Creación de la entidad `Usuario` y todos sus complementos en el back-end: repositorio, servicio y controlador, con validación de datos y cifrado de contraseña. |
| **Criterios de aceptación** | 1. Se crea la clase `Usuario` con los atributos: nombre, apellido, correo electrónico, contraseña cifrada, rol y fecha de registro. |
| | 2. Se crea `UsuarioRepository` para interactuar con la base de datos y realizar operaciones CRUD sobre los usuarios. |
| | 3. Se crea `UsuarioController` para exponer las rutas necesarias para registrar, consultar, actualizar y eliminar usuarios. |
| | 4. Se crea `UsuarioService` para manejar la lógica de negocio relacionada con los usuarios. |
| | 5. El sistema debe validar que los datos del usuario sean correctos antes de ser guardados (correo válido, contraseña segura, campos obligatorios no vacíos). |
| | 6. El sistema debe verificar que el correo electrónico no esté previamente registrado antes de crear un nuevo usuario. |
| | 7. La contraseña debe ser cifrada antes de almacenarse en la base de datos usando BCrypt. |
| **DoD** | 1. La entidad `Usuario` está creada correctamente en la base de datos. |
| | 2. El repositorio `UsuarioRepository` está implementado y probado. |
| | 3. El controlador `UsuarioController` expone las rutas necesarias y está probado. |
| | 4. El servicio `UsuarioService` está creado de manera adecuada dentro del paquete `service`. |
| | 5. La lógica de validación de datos y cifrado de contraseña está implementada y funcionando correctamente. |
| | 6. El sistema responde con mensajes de error claros cuando los datos son inválidos o el correo ya existe. |
| | 7. Todas las funcionalidades son probadas y verificadas con pruebas unitarias e integradas. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Crear la entidad Usuario en el back-end y en la base de datos | Definir la entidad `Usuario` con sus atributos (nombre, apellido, correo, contraseña, rol, fecha de registro) y sus restricciones de columna. |
| Crear el servicio UsuarioService | Implementar la lógica de negocio para registrar, consultar, actualizar y eliminar usuarios, incluyendo el cifrado de contraseña y la validación de correo único. |
| Crear el repositorio UsuarioRepository | Crear el repositorio para gestionar los usuarios en la base de datos utilizando Spring Data JPA, incluyendo un método para buscar por correo electrónico. |
| Crear el controlador UsuarioController | Implementar el controlador con las rutas necesarias para el registro y gestión de usuarios a través de la API, asegurando que los datos sean validados antes de ser persistidos. |

---

## HU-12: Vistas de inicio de sesión y registro

**Card:** Yo, como usuario, quiero poder iniciar sesión o crear una cuenta desde la pantalla inicial de la aplicación, para acceder al dashboard de forma segura y personalizada.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Maquetación e implementación de las vistas de inicio de sesión y registro, con navegación entre ellas y restricción de acceso al dashboard para usuarios no autenticados. |
| **Criterios de aceptación** | 1. Al ejecutar el archivo HTML, la primera vista que se muestra es la de inicio de sesión. |
| | 2. La vista de inicio de sesión contiene campos para ingresar correo/usuario y contraseña, y un botón para iniciar sesión. |
| | 3. Existe un botón "Crear cuenta" en la vista de inicio de sesión que redirige al usuario a la vista de registro. |
| | 4. La vista de registro contiene los campos necesarios para crear una nueva cuenta (nombre, correo, contraseña, confirmación de contraseña). |
| | 5. El usuario no puede acceder al dashboard si no ha iniciado sesión o creado una cuenta exitosamente. |
| | 6. Ambas vistas son visualmente diferenciadas y claras para el usuario. |
| **DoD** | 1. Ambas vistas están maquetadas en HTML con sus respectivos campos y botones. |
| | 2. La navegación entre la vista de login y la de registro funciona correctamente. |
| | 3. El acceso al dashboard está bloqueado si el usuario no está autenticado. |
| | 4. Las vistas son visualmente consistentes con el resto de la aplicación. |
| | 5. El código HTML está estructurado, comentado y libre de errores de sintaxis. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Implementar vista de inicio de sesión | Crear e implementar la vista de inicio de sesión en HTML con sus campos (usuario/correo y contraseña) y el botón de "Iniciar sesión", redirigiendo al dashboard si los campos se llenan correctamente. |
| Implementar vista para crear una cuenta | Crear e implementar la vista de registro en HTML con sus campos (nombre, correo, contraseña y confirmación) y el botón de "Crear cuenta", redirigiendo al dashboard si los campos están llenados correctamente. |
| Implementar navegación entre ambas vistas | Implementar la navegación entre las dos vistas: el botón "Crear cuenta" en el login debe redirigir a la vista de registro, y agregar un enlace de regreso al login desde el registro. |
| Implementar la restricción de acceso al dashboard | Redirigir automáticamente al login si el usuario intenta acceder al dashboard sin haber iniciado sesión. |

---

## HU-13: Implementación de botones de acceso directo en el panel lateral izquierdo

**Card:** Yo, como usuario, quiero que los botones "Materias", "Tareas" y "Calculadora de notas" del panel izquierdo del dashboard funcionen correctamente, para poder acceder de forma rápida a cada una de estas vistas.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación de la navegación funcional de los botones de acceso directo del panel lateral izquierdo hacia las vistas de asignaturas, tareas y calculadora de notas. |
| **Criterios de aceptación** | 1. El botón "Asignaturas" en el panel izquierdo redirige al usuario a una vista con la lista de asignaturas. |
| | 2. El botón "Tareas" en el panel izquierdo redirige al usuario a una vista con la lista de tareas. |
| | 3. El botón "Calculadora de notas" en el panel izquierdo redirige al usuario a una vista con la calculadora de notas funcional. |
| | 4. Las 3 vistas de lista existen y son accesibles desde el dashboard. |
| | 5. Los botones tienen retroalimentación visual al ser clickeados (hover, active, etc.). |
| | 6. El usuario puede regresar al dashboard desde todas las vistas. |
| **DoD** | 1. Los botones del panel izquierdo tienen su navegación implementada y funcional. |
| | 2. Las vistas de lista de tareas y asignaturas están maquetadas en HTML con estructura básica. |
| | 3. La navegación de ida y vuelta entre el dashboard y todas las vistas funciona sin errores. |
| | 4. El código está libre de errores de sintaxis y correctamente comentado. |
| **Prioridad** | Baja |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Vinculación del botón de Asignaturas | Conectar el botón existente del panel izquierdo con la vista de lista de asignaturas mediante la lógica de navegación correspondiente. |
| Vinculación del botón de Tareas | Conectar el botón existente del panel izquierdo con la vista de lista de tareas mediante la lógica de navegación correspondiente. |
| Creación e implementación de la vista de lista de Asignaturas | Crear la estructura HTML básica de la vista de lista de asignaturas con un contenedor donde se listarán las asignaturas. |
| Creación e implementación de la vista de lista de Tareas | Crear la estructura HTML básica de la vista de lista de tareas con un contenedor donde se listarán las tareas. |

---

## HU-14: Vista de calendario interactivo con integración de tareas

**Card:** Yo, como usuario, quiero que el calendario del dashboard se expanda al hacerle clic y pueda seleccionar un día específico para verlo en detalle, para organizar y visualizar mis tareas según su fecha y hora de entrega de forma clara e intuitiva.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación del calendario interactivo con expansión, navegación por meses, vista de día con tareas y sincronización con el back-end. |
| **Criterios de aceptación** | 1. Al hacer clic en el calendario, este se expande y ocupa todo el espacio del dashboard a excepción de la franja izquierda. |
| | 2. El calendario expandido permite navegar entre meses y seleccionar un día específico para ver su vista detallada. |
| | 3. Al seleccionar un día, se muestra una vista del día con las tareas registradas ordenadas por hora de entrega. |
| | 4. Cuando el usuario registra una nueva tarea con fecha y hora de entrega, esta aparece automáticamente en el calendario en el día correspondiente. |
| | 5. El usuario puede cerrar o contraer el calendario para volver a la vista normal del dashboard. |
| | 6. Los días que tienen tareas registradas tienen algún indicador visual que los diferencia de los días vacíos. |
| **DoD** | 1. El calendario está implementado en el front-end con la funcionalidad de expansión y contracción. |
| | 2. La vista de día muestra correctamente las tareas con su hora de entrega. |
| | 3. El back-end expone un endpoint para consultar las tareas filtradas por fecha. |
| | 4. La base de datos almacena correctamente la fecha y hora de entrega de cada tarea. |
| | 5. Al registrar una nueva tarea, el calendario se actualiza reflejando la nueva entrada en la fecha correspondiente. |
| | 6. La integración entre el front-end, back-end y BD funciona correctamente de extremo a extremo. |
| | 7. El código está libre de errores y correctamente comentado. |
| **Prioridad** | Media |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Implementación de la expansión y contracción del calendario | Agregar la lógica en HTML/JS para que al hacer clic en el calendario este se expanda ocupando el área del dashboard excepto la franja izquierda, y pueda contraerse nuevamente. |
| Maquetación del calendario mensual y vista de día | Desarrollar la estructura HTML del calendario en su vista mensual con navegación entre meses, y la vista de día con un listado de tareas ordenadas por hora de entrega. |
| Endpoint para consultar tareas por fecha | Crear en Spring Boot el endpoint que reciba una fecha como parámetro y retorne las tareas del usuario correspondientes a ese día, incluyendo su hora de entrega. |
| Verificación y ajuste del campo de fecha y hora en la entidad Tarea | Revisar y ajustar los campos de fecha y hora de entrega en la entidad `Tarea` en H2 para asegurarse de que tengan el tipo de dato adecuado. |
| Integración del calendario con el back-end | Conectar la vista del calendario con el endpoint de tareas por fecha, de modo que al seleccionar un día se consulten y muestren las tareas correspondientes, y al crear una nueva tarea esta quede visible automáticamente. |

---

## HU-15: Visualización de asignaturas en el horario semanal

**Card:** Yo, como usuario, quiero que cuando registre una asignatura esta aparezca automáticamente en el horario semanal según su día y hora configurados, para tener una visión clara y organizada de mi semana académica.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación del horario semanal que muestra las asignaturas registradas en sus bloques de día y hora correspondientes, con integración completa entre front-end, back-end y base de datos. |
| **Criterios de aceptación** | 1. Cuando el usuario registra una asignatura con día(s) y horario, esta aparece en el bloque correspondiente del horario semanal. |
| | 2. El horario semanal muestra los 7 días de la semana con franjas horarias que permiten ubicar visualmente cada asignatura. |
| | 3. Si una asignatura tiene varios días a la semana, aparece en cada uno de los días configurados. |
| | 4. Cada asignatura se muestra con su nombre y su hora de inicio y fin dentro del bloque correspondiente. |
| | 5. Si dos asignaturas se solapan en el mismo día y hora, se visualizan de forma que ambas sean legibles. |
| | 6. El horario semanal se actualiza automáticamente cada vez que se registra, edita o elimina una asignatura. |
| **DoD** | 1. El horario semanal está implementado en el front-end y muestra correctamente las asignaturas registradas. |
| | 2. El back-end expone un endpoint que retorna las asignaturas del usuario con sus días y horarios. |
| | 3. La base de datos almacena correctamente los días y horarios de cada asignatura. |
| | 4. La integración entre el front-end, back-end y BD funciona correctamente de extremo a extremo. |
| | 5. El horario refleja en tiempo real cualquier cambio realizado sobre las asignaturas. |
| | 6. El código está libre de errores y correctamente comentado. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Verificación y ajuste de campos de día y horario en la entidad Asignatura | Revisar y ajustar los campos de día(s), hora de inicio y hora de fin en la entidad `Asignatura` en H2 para asegurarse de que tengan el tipo de dato adecuado. |
| Endpoint para consultar asignaturas con sus horarios | Crear en Spring Boot el endpoint que retorne todas las asignaturas del usuario incluyendo sus días y franjas horarias, para ser consumido por el horario semanal en el front-end. |
| Integración del horario semanal con el back-end | Conectar el horario semanal con el endpoint de asignaturas, de modo que al cargar la vista se consulten y posicionen automáticamente los bloques de cada asignatura en su día y hora correspondientes. |
| Renderizado dinámico de bloques de asignatura | Implementar la lógica en JS para generar y posicionar dinámicamente los bloques de cada asignatura dentro del horario según los datos retornados por el back-end, contemplando asignaturas con múltiples días. |

---

## HU-16: Autenticación de usuarios mediante login

**Card:** Yo, como usuario, quiero poder iniciar sesión con mi usuario/correo y contraseña, para que el sistema me identifique como un usuario único y me dé acceso a mi información personal dentro de la aplicación.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación del flujo completo de autenticación: endpoint de login en el back-end, gestión de sesión activa y conexión con el formulario del front-end. |
| **Criterios de aceptación** | 1. El formulario de login envía las credenciales (usuario/correo y contraseña) al back-end para su validación. |
| | 2. El sistema identifica y diferencia correctamente a cada usuario registrado en la base de datos. |
| | 3. Si las credenciales son correctas, el usuario es redirigido al dashboard con su sesión activa. |
| | 4. Si las credenciales son incorrectas, se muestra un mensaje de error claro en el formulario. |
| | 5. La contraseña se almacena de forma segura en la base de datos (cifrada). |
| | 6. Un usuario no puede acceder a los datos de otro usuario. |
| **DoD** | 1. El endpoint de login está implementado en Spring Boot y valida correctamente las credenciales. |
| | 2. La entidad `Usuario` está creada en H2 con sus campos necesarios y las contraseñas almacenadas de forma cifrada. |
| | 3. El front-end envía las credenciales al back-end y gestiona correctamente la respuesta. |
| | 4. La sesión del usuario se mantiene activa tras el login exitoso y restringe el acceso a datos de otros usuarios. |
| | 5. El flujo completo de extremo a extremo funciona sin errores. |
| | 6. El código está libre de errores y correctamente comentado. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| Implementación del endpoint de login | Crear en Spring Boot el endpoint que reciba las credenciales del usuario, las valide contra la base de datos y retorne una respuesta indicando éxito o fallo, incluyendo el cifrado de contraseña con BCrypt. |
| Configuración de sesión de usuario | Implementar la lógica en Spring Boot para mantener la sesión activa tras un login exitoso, de modo que las siguientes peticiones puedan identificar al usuario autenticado y restringir el acceso a sus propios datos. |
| Conexión del formulario de login con el back-end | Agregar la lógica en el formulario de login para enviar las credenciales al endpoint correspondiente, gestionar la respuesta del servidor y redirigir al dashboard en caso de éxito o mostrar un mensaje de error en caso de fallo. |
| Implementación del registro de nuevo usuario | Conectar el formulario de creación de cuenta con un endpoint en Spring Boot que reciba los datos del nuevo usuario, cifre la contraseña y lo almacene en H2, verificando que el correo o usuario no esté ya registrado. |

---

## HU-17: Calculadora de nota mínima para aprobar por asignatura

**Card:** Yo, como usuario, quiero ver las calificaciones registradas de una asignatura en modo de solo lectura y, al presionar "Calcular", que el sistema rellene automáticamente los campos de nota vacíos con el valor mínimo necesario en cada calificación para obtener un promedio final de 3.0, para saber exactamente cuánto necesito sacar en cada evaluación pendiente.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Implementación de la vista de calculadora de nota mínima, con carga de calificaciones desde el back-end, lógica de cálculo en el front-end y navegación hacia y desde la vista de calificaciones editable. |
| **Criterios de aceptación** | 1. La vista de la calculadora muestra las calificaciones de la asignatura con sus nombres, porcentajes y notas registradas, sin permitir edición inline. |
| | 2. Los campos de nota que ya tienen valor registrado se muestran como texto no editable. |
| | 3. Los campos de nota que están vacíos se muestran visualmente diferenciados como "pendientes". |
| | 4. Al hacer clic en "Calcular", el sistema distribuye la nota mínima necesaria entre las calificaciones pendientes para que el promedio ponderado final sea exactamente 3.0. |
| | 5. Si con las notas ya registradas el promedio supera 3.0 independientemente de las pendientes, el sistema informa al usuario que ya tiene el promedio asegurado. |
| | 6. Si es matemáticamente imposible alcanzar 3.0, el sistema muestra un mensaje de advertencia claro. |
| | 7. Hay un botón o enlace visible que redirige al usuario a la vista de calificaciones editable de esa asignatura. |
| **DoD** | 1. La vista de calculadora está maquetada en HTML y es accesible desde la vista de calificaciones de la asignatura. |
| | 2. El back-end expone un endpoint que retorna todas las calificaciones de una asignatura con sus nombres, porcentajes y notas registradas. |
| | 3. La lógica de cálculo de nota mínima está implementada en JS y funciona correctamente para los tres casos: promedio ya asegurado, cálculo exitoso y promedio inalcanzable. |
| | 4. Los campos vacíos se rellenan visualmente con el resultado del cálculo al presionar "Calcular". |
| | 5. La integración entre el front-end y el back-end funciona correctamente de extremo a extremo. |
| | 6. El código está libre de errores y correctamente comentado. |
| **Prioridad** | Media |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| [Front] Maquetación de la vista de calculadora | Crear la estructura HTML de la vista de calculadora mostrando la tabla de calificaciones en modo solo lectura, diferenciando visualmente las notas registradas de las pendientes, con el botón "Calcular" y el enlace de redirección a la vista de calificaciones editable. |
| [Back] Endpoint para obtener calificaciones por asignatura | Crear o verificar en Spring Boot el endpoint GET `/calificaciones/asignatura/{id}` que retorne todas las calificaciones de una asignatura incluyendo nombre y porcentaje. |
| [Front + Back] Carga de calificaciones desde el back-end | Conectar la vista de calculadora con el endpoint del back-end para cargar y renderizar dinámicamente las calificaciones de la asignatura seleccionada al abrir la vista. |
| [Front] Lógica de cálculo de nota mínima | Implementar en JS el algoritmo que, dados los porcentajes y notas ya registradas, calcule el valor mínimo necesario en cada calificación pendiente para alcanzar un promedio de 3.0, contemplando los tres escenarios: promedio ya asegurado, cálculo exitoso y promedio inalcanzable. |
| [Front] Navegación hacia y desde la calculadora | Implementar la navegación de entrada a la calculadora desde la vista de calificaciones de la asignatura, y el enlace de salida que redirige al usuario de vuelta a la vista editable cuando desea modificar alguna calificación. |

---

## HU-18: Persistencia de calificaciones en base de datos

**Card:** Yo, como administrador, quiero que las calificaciones que se registran, editan o eliminan en una asignatura se guarden, para no perder mi información al recargar la página o cerrar el navegador.

| Campo | Detalle |
|-------|---------|
| **Descripción** | Integración completa de las operaciones CRUD de calificaciones con la base de datos, reemplazando el almacenamiento en memoria local por persistencia real a través del back-end. |
| **Criterios de aceptación** | 1. Al registrar una nueva calificación, esta se envía al back-end y queda almacenada en la base de datos. |
| | 2. Al abrir la vista de calificaciones de una asignatura, las calificaciones se cargan desde el back-end y no desde memoria local. |
| | 3. Al editar una calificación existente (nombre, nota o porcentaje), el cambio se persiste en la base de datos. |
| | 4. Al eliminar una calificación, esta se elimina también de la base de datos. |
| | 5. El cálculo del promedio ponderado sigue funcionando correctamente con los datos cargados desde el back-end. |
| | 6. Si el back-end no responde, se muestra un mensaje de error claro al usuario sin romper la vista. |
| **DoD** | 1. La entidad `Calificacion` es eliminada del proyecto y toda la lógica de persistencia se consolida en `Nota`. |
| | 2. El `gradesStore` del front-end deja de ser la fuente de verdad y pasa a ser únicamente un caché temporal de los datos cargados desde el back-end. |
| | 3. Los endpoints POST, GET, PUT y DELETE de `/notas` están integrados con el front-end para las operaciones de creación, carga, edición y eliminación respectivamente. |
| | 4. Al recargar la página, las calificaciones de todas las asignaturas se recuperan correctamente desde la base de datos. |
| | 5. El código está libre de errores y correctamente comentado. |
| **Prioridad** | Alta |

**Tareas:**

| Tarea | Descripción |
|-------|-------------|
| [Front + Back] Carga de calificaciones al abrir la vista | Reemplazar la lectura del `gradesStore` por una llamada a GET `/notas/asignatura/{id}` al abrir la vista de calificaciones, poblando el store con los datos reales de la base de datos. |
| [Front + Back] Persistencia al registrar una calificación | Conectar el formulario de registro de calificaciones con el endpoint POST `/notas`, de modo que al agregar una nueva fila esta quede almacenada en la base de datos y no solo en memoria. |
| [Front + Back] Persistencia al editar una calificación | Conectar la edición inline de calificaciones con el endpoint PUT `/notas/{id}`, de modo que cada cambio confirmado se persista en la base de datos. |
| [Front + Back] Persistencia al eliminar una calificación | Conectar el botón de eliminar calificación con el endpoint DELETE `/notas/{id}`, de modo que la eliminación se refleje también en la base de datos. |