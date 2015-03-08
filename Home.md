# CursoEJBMarzo2015

##Temario

* [Historia de JAVA EE](#historia)
* [Arquitectura JAVA EE 6](#arquitectura)
* [¿Qué es un EJB](#que-es-un-ejb)
* [Cuando usar un EJB](#cuando-usar-un-ejb)
* [Tipos de EJB’s](#tipos-de-ejb)


###Historia

![hist](http://snag.gy/hHK2C.jpg)

###Arquitectura

![arq](http://snag.gy/9bbNh.jpg)

###Que Es un EJB

* Un EJB es un «Enterprise Java Bean».

* Es un componente java del lado del servidor que encapsula la lógica de negocio de alguna aplicación.

* Un EJB corre en un contenedor de EJB’s



###Cuando Usar un EJB

* Cuando necesitas escalabilidad (ejb’s pueden distribuirse a través de múltiples servidores y para el cliente es transparente)

* Cuando necesitas manejar transacciones.

* Cuando el servicio es accesado por diferentes tipos de clientes.

* Cuando quieres delegar la gestión de la concurrencia.

* Cuando requieres seguridad.

* Cuando requieres portabilidad.

###Tipos de EJB

* Session Beans pueden ser stateless, stateful, o singleton dependiendo de la necesidad del negocio.

* Message-driven beans (MDBs) son invocados asincrónicamente en respuesta a diferentes eventos externos asociados con colas de mensaje.

