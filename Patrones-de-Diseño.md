# Patrones de Diseño Implementados

## Patrones Creacionales

### UsuarioBuilder

**Descripción:**
Permite construir objetos complejos paso a paso, separando la construcción del objeto de su representación final.

**Justificación:**
Se añadió porque crear un Usuario requiere validar y asignar múltiples campos obligatorios. Sin el Builder, esa lógica de validación estaría dispersa o dependería de constructores con muchos parámetros, lo que es propenso a errores.

**Implementación:**
La clase UsuarioBuilder en com.studyhub.model encadena métodos como nombre(), correo(), password(), etc., y al final build() valida que ningún campo esté vacío antes de crear el Usuario. Es usado por AuthFacade en el método registrar().

### HorarioBuilder
**Descripción:**
Construye, de igual manera, objetos de transferencia de datos paso a paso

**Justificación:**
Se añadió para construir objetos horarioDTO de forma controlada y legible, asignando cada campo del horario (asignatura, día, franja, aula, profesor) de manera encadenada.

**Implementación:**
La clase HorarioBuilder en com.studyhub.service.builder encadena métodos como conAsignatura(), enDia(), conFranja(), etc., y finaliza con build() que retorna el horarioDTO.

## Patrones Estructurales

### Facade — AuthFacade

**Descripción:**
Proporciona una interfaz simplificada a un conjunto de interfaces más complejas dentro de un subsistema.

**Justificación:**
Se añadió para simplificar las operaciones de autenticación, ocultando la complejidad de coordinar UsuarioBuilder, UsuarioService y el manejo de errores detrás de dos métodos simples: registrar() y login().

**Implementación:**
La clase AuthFacade en com.studyhub.service.facade recibe un RegistroRequest o LoginRequest y se encarga internamente de construir el usuario con UsuarioBuilder, delegarlo a UsuarioService y retornar un AuthResponse estandarizado.

### Facade — horarioFacade

**Descripción:**
Igual que el anterior, simplifica el acceso a un subsistema complejo.

**Justificación:**
Se añadió para unificar en un solo método la consulta del horario completo de un usuario, coordinando internamente AsignaturaService y HorarioRepository sin que el controlador tenga que conocer esa lógica.

**Implementación:**
La clase horarioFacade en com.studyhub.service.facade recibe un userId, obtiene las asignaturas mediante AsignaturaService y las transforma a horarioDTO mediante HorarioRepository.

### Decorator — TareaDecorator

**Descripción:**
Añade responsabilidades adicionales a un objeto dinámicamente, envolviendo el objeto original sin modificar su clase.

**Justificación:**
Se añadió para enriquecer la representación visual de una Tarea según su estado, añadiendo emojis indicadores sin modificar la entidad Tarea directamente. Así la lógica de presentación queda separada del dominio.

**Implementación:**
En com.studyhub.service.decorator. La interfaz TareaBase define el método mostrar(). TareaSimple envuelve una Tarea y retorna su título. TareaDecorator es la clase abstracta que contiene una referencia a TareaBase. TareaProximaDecorator añade el emoji "🟡" y TareaVencidaDecorator añade el emoji "🔴". Es orquestado por TareaNotificacionService en el método procesarTarea().

## Patrones Comportamentales

### Observer — HorarioDataSubject

**Descripción:**
Define una dependencia uno a muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes son notificados y actualizados automáticamente.

**Justificación:**
Se añadió para que cuando los datos del horario cambien o se carguen desde el backend, todos los componentes visuales del frontend que dependen de esos datos se actualicen automáticamente sin necesidad de que estén acoplados directamente entre sí. Así la carga de datos queda separada del renderizado.

**Implementación:**
En horarioObserver.js en el frontend. HorarioDataSubject actúa como el sujeto observable, manteniendo una lista de observadores en observers[] y exponiendo dos métodos: subscribe() para registrar observadores y notify() para notificarlos a todos cuando llegan datos nuevos. GridRenderer actúa como el observador concreto, con su método update() que recibe los datos y dibuja los bloques del horario. La suscripción se hace con HorarioDataSubject.subscribe(GridRenderer.update), lo que significa que cada vez que se llame notify() con datos nuevos, GridRenderer los procesará automáticamente.

### Strategy — EstadoStrategy

**Descripción:**
Define una familia de algoritmos intercambiables encapsulados en clases separadas, permitiendo variar el algoritmo usado en tiempo de ejecución.

**Justificación:**
Se añadió para determinar el estado de una tarea (vencida, próxima o pendiente) sin usar cadenas de if-else en el servicio. Cada regla de negocio queda aislada en su propia clase, facilitando añadir nuevos estados sin modificar el código existente.

**Implementación:**
En com.studyhub.service.strategy. La interfaz EstadoStrategy define aplica() y getEstado(). Las tres implementaciones son EstadoVencidaStrategy, EstadoProximaStrategy y EstadoPendienteStrategy. EstadoTareaService tiene una lista de estrategias y las recorre hasta encontrar la que aplica para una tarea dada.

### Strategy — PasswordEncryptionStrategy

**Descripción:**
Igual que el anterior, encapsula un algoritmo de encriptación intercambiable.

**Justificación:**
Se añadió para desacoplar la lógica de encriptación de contraseñas del servicio de usuario. Si en el futuro se quisiera cambiar BCrypt por otro algoritmo, solo habría que crear una nueva implementación sin tocar UsuarioService.

**Implementación:**
En com.studyhub.service.strategy. La interfaz PasswordEncryptionStrategy define encrypt() y matches(). La única implementación actual es BCryptEncryptionStrategy, que usa BCryptPasswordEncoder de Spring Security. Es inyectada en UsuarioService mediante el constructor.