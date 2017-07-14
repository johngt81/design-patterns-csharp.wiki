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

Observer


Concrete Observer

![](https://static.dzone.com/dz1/dz-files/observer_pattern.PNG)

Cuando usar observer?
Cuando un objeto debe este pendiente de los cambios en otro. Se define una dependencia de uno a muchos, de manera que cuando ocurre un cambio en el objeto subject este notifica del cambio a los objetos observer.

Caso aplicado
El cliente pide que se envíen notificaciones por correo y sms cada vez que se agrega un nuevo docket al sistema.
El subject sera el objeto que recibe los nuevos dockets y los observers serán los objetos que envían notificaciones por correo y sms. De esta forma la llegada de nuevo docket representa un cambio en el estado del objeto subject.

Supongamos que el cliente pide agregar un nuevo método de notificación. Para satisfacer este requerimiento se puede crear una clase fax que implemente la interfaz de observer, la cual deberá ser registrada en el objeto subject. El uso de interfaces nos permite mantener un bajo acoplamiento entre clases.
 




