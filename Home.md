# Design Patterns

## Behavioral Design Patterns

### Observer

El patron Observer esta dentro de la categoria de patrones de comportamiento, los cuales ofrecen guia sobre la comunicacion entre objetos en escenarios complejos. Observer sigue el modelo de un objeto al cual llamaremos el subject y un grupo de objetos observer que serán notificados de los cambios de estado del subject. 

![](https://en.wikipedia.org/wiki/Observer_pattern#/media/File:Observer.svg)

Caso practico
Supongamos que nuestro cliente pide que se envien notificaciones por correo y sms cada que se agrega un nuevo docket al sistema.
Esto podriamos resolverlo de la siguiente manera

Ejemplo

¿Cual es el problema con esta solucion?
Clases altamente acopladas
Se viola el principio de single responsability

¿De que manera lo resolvemos?

Ejemplo

De esta forma se pueden agregar mas metodos de notificacion sin necesidad de modificar el codigo existente.
Por ejemplo, agreguemos el metodo fax.





