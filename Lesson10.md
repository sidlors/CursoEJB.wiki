Ventajas de AOP: 

  - Reutilización: Por la externalización de código, que puede ser utilizado a través de múltiples objetos sin implementaciones redundantes. 
  - Separación de preocupación: Externalizar código crea más separación de preocupación, lo que le permite cambiar el comportamiento de ejecución de código aspecto sin tener que cambiar la implementación del objeto. 
  - Consistencia: AOP se puede utilizar para crear la consistencia dentro de una aplicación.

los frameworks dan soporte transversales en términos de un ciclo de vida método de invocación:

* Inicio de una invocación de método
* Fin de una invocación de método
* Procesamiento de excepción como resultado de la invocación de métodos Un interceptor:
* Método se puede definir en una misma clase de destino o en una clase interceptor asociada a la clase de destino
* Clase es distinta de la clase de objetivo.
- Sus métodos son invocados en respuesta a las invocaciones y eventos del ciclo de vida de la clase de destino

![](http://snag.gy/2gz2v.jpg)

###Receta para implementar AOP

##@AroundInvoke

* El método a ejecutar se anota con @AroundInvoke
* La clase no puede tener mas de un @AroundInvoke
* No «estatic» o «final», debe regresar Object 
* @AroundInvoke se invoca con el contexto transaccional y de seguridad

##@Interceptors

* Una vez teniendo nuestro interceptor, el EJB lo puede implementar con la anotación @Interceptors(Clase.class)
* En donde «Clase.class» es la clase con el método @AroundInvoke

![](http://snag.gy/BrKQI.jpg)