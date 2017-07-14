# Design Patterns

## Behavioral Design Patterns

### Observer Pattern

**Definición:** El patrón de diseño Observer está dentro de la categoría de patrones de comportamiento, los cuales ofrecen guía sobre la comunicación entre objetos en escenarios complejos. Observer sigue el modelo de un objeto al cual llamaremos el subject y un grupo de objetos observers que serán notificados de los cambios de estado del subject. 

**Propósito:** Proporcionar una forma de resolver la comunicación de objetos de uno a muchos.

**Cuando usar:**
* Cuando varios objetos deben estar pendientes de los cambios de estado en otro.

**Participantes:**
_Subject_
* Define los métodos para agregar y remover observers.
* Define un método para notificar de sus cambios de estado.

_Concrete Subject_
* Implementa los métodos para agregar y remover observers.
* Implementa un método para notificar de sus cambios de estado.

_Observer_
* Define un método que se invocará tras recibir una notificación del subject.

_Concrete Observer_
* Implementa un método que se invocará tras recibir una notificación del subject.

_Ventajas:_
* Desacoplamiento de clases.
* Permite agregar o eliminar observers sin necesidad de moficar el subject.

_Desventajas_
* No se especifica al receptor de una actualización. Se envía a todos.

_Malas prácticas_
* Si no se implementa correctamente pueden ocurrir problemas de performance.

![](https://static.dzone.com/dz1/dz-files/observer_pattern.PNG)