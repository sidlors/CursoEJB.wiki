##Nuestro progreso

![](http://snag.gy/jfV8j.jpg)

_____________________________

###_CallBacks_

Callback es un mecanismo en el que el ciclo de vida de un ejb puede ser interceptado, la especificación EJB 3.1  nos provee de anotaciones para manejar los métodos que tiene esta tarea. el contenedor EJB Container  llama a estros métodos que podemos definir dentro del ejb mismo o si se prefiere en una clase separada



###Ciclo de Vida de un EJB Stateless

EJB- Ciclo de vida de un Stateless

* El contenedor recibe una petición al bean y decide crearlo, inyecta dependencias (otro EJB) y manda a llamar a __@PostConstruct__

* En ready se pueden mandar a llamar los métodos del bean

* Cuando el contenedor decide remover el bean se llama a __@PreDestroy__

![](http://snag.gy/mp48e.jpg)

###Ciclo de Vida de un EJB Stateful

* El contenedor decide si lo remueve o lo crea dependiendo del pool de beans

* En el estado ready se pueden mandan a llamar los métodos del bean

* __@Remove__ solo existe con Stateful y se manda a llamar antes que  __@PreDestroy__

![](http://snag.gy/GH3wT.jpg)