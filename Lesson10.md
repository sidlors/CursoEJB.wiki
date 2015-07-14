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
