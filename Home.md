# CursoEJBMarzo2015

##Temario

* [Historia de JAVA EE](#historia)
* [Arquitectura JAVA EE 6](#arquitectura)
* [¿Qué es un EJB?](#que-es-un-ejb)
* [¿Cuándo usar un EJB?](#cuando-usar-un-ejb)
* [Tipos de EJB’s](#tipos-de-ejb)


###Historia

![hist](http://snag.gy/hHK2C.jpg)

###Arquitectura  [^](#temario)

![arq](http://snag.gy/9bbNh.jpg)

###Que Es un EJB [^](#temario)

* Un EJB es un «Enterprise Java Bean».

* Es un componente java del lado del servidor que encapsula la lógica de negocio de alguna aplicación.

* Un EJB corre en un contenedor de EJB’s



###Cuando Usar un EJB [^](#temario)

* Cuando necesitas escalabilidad (ejb’s pueden distribuirse a través de múltiples servidores y para el cliente es transparente)

* Cuando necesitas manejar transacciones.

* Cuando el servicio es accesado por diferentes tipos de clientes.

* Cuando quieres delegar la gestión de la concurrencia.

* Cuando requieres seguridad.

* Cuando requieres portabilidad.

###Tipos de EJB [^](#temario)

* Session Beans pueden ser [stateless](#stateless-session-bean), [stateful](#stateful-session-bean), o [singleton](#singleton) dependiendo de la necesidad del negocio.

* Message-driven beans (MDBs) son invocados asincrónicamente en respuesta a diferentes eventos externos asociados con colas de mensaje.

###Stateful Session Bean [^](#temario)

* Son EJB’s que mantienen estado el tiempo que dure la conversación de cliente, similar a la HttpSession de los servlets.

* Se usan cuando requieres guardar el estado relacionado con el cliente atraves de sus métodos invocados

###Stateless Session Bean [^](#temario)

* Este tipo de bean existen en un pool del contenedor, el cual decide que bean servirá el request requerido. A diferencia del Stateful, este bean solo mantiene la relación con el cliente mediante un método a la vez.

* Tienen un mejor performance ya que no necesitan guardar el estado con el cliente.

* Este bean se puede exponer también como web service, por lo tanto es mas escalable.

* Se pueden configurar tareas genéricas por instancia mandando, por ejemplo, un mail al terminar de ejecutar un método

###Singleton (Nuevo en ejb 3.1) [^](#temario)

* Solamente hay una instancia de ese bean por aplicación, parecido a un bean singleton de Spring.
* Este bean puede tener código sincronizado.
* Se necesita configurar este Ben cuando inicializa y cuando se tira el servidor.
* Este bean también puede exponerse por medio de web services


##Acceso a los EJB «Local Access» [^](#temario)

* Este tipo de accceso se utiliza cuando queremos consumirlos en la misma aplicación es decir, lo puede consumir un servlet u otro ejb.

* Se pueden combinar el local con el remote.

* En la version 3.1 se puede utilizar la **local-no-interface**

