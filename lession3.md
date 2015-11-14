##Objetivos a cubrir

* [¿Qué es un EJB?](#que-es-un-ejb)
* [¿Cuándo usar un EJB?](#cuando-usar-un-ejb)
* [Tipos de EJB’s](#tipos-de-ejb)

###¿Que es un EJB? 

* Un EJB es un «Enterprise Java Bean».

* Es un componente java del lado del servidor que encapsula la lógica de negocio de alguna aplicación. 

* Un EJB corre en un contenedor de EJB’s

Visto programaticamente un EJB es un __POJO__ + __Anotacion @__

> "Un objeto POJO es una instancia de una clase que no extiende ni implementa nada en especial. Por ejemplo, un Servlet tiene que extender de HttpServlet y sobrescribir sus métodos, por lo tanto no es un POJO."

![pojo](http://snag.gy/xma7M.jpg)

###¿Cuando Usar un EJB? 

* Cuando necesitas escalabilidad (ejb’s pueden distribuirse a través de múltiples servidores y para el cliente es transparente)

* Cuando necesitas manejar [transacciones](Lesson8#transacciones)

* Cuando el servicio es accedido por diferentes tipos de clientes gracias a sus [interfaces locales y remotas](lession4#acceso-a-los-ejb-interfaces).

* Cuando quieres delegar la gestión de la concurrencia.

* Cuando requieres seguridad.

* Cuando requieres portabilidad. __Es posible exponer ciertos ejb's como un web services, ejb singleton, ejb MDB y ejb Stateless pueden ser expuestos como web services, solo Stateful no puede ser expuesto  como un servicio web__

:eyes: Imagina a un desarrollador que esta eligiendo las mas apropiadas tecnologias para cada aplicacion (web, negocios, servicios web, procesos batch), EJB le servirian

1. Como un web service endpoint que atiende a clientes java o no java (c, c++,python, cobol) 
1. Cuando quieres un carrito de compras que persista atra vez de multiples sesiones con un mismo cliente




###Como definimos los distintos tipos de EJB

Los __Session Beans__ que dependen de la necesidad del negocio:

* 1) [stateless](#stateless-session-bean)  (Los vamos a anotar con **@Stateless**)
* 2) [stateful](#stateful-session-bean)    (Los vamos a anotar con **@Stateful**)
* 3) [singleton](#singleton)               (Los vamos a anotar con **@Singleton**)

__Message-driven beans__ (MDBs) son invocados asincrónicamente en respuesta a diferentes eventos externos asociados con colas de mensaje.

________________________________________________________________________________________________________________

###Stateful Session Bean

* Son EJB’s que mantienen estado el tiempo que dure la conversación de cliente, similar a la HttpSession de los servlets.

* Se usan cuando requieres guardar el estado relacionado con el cliente a través de sus métodos invocados

###Stateless Session Bean

* Este tipo de bean existen en un pool del contenedor, el cual decide que bean servirá el request requerido. A diferencia del Stateful, este bean solo mantiene la relación con el cliente mediante un método a la vez.

* Tienen un mejor performance ya que no necesitan guardar el estado con el cliente.

* Este bean se puede exponer también como web service, por lo tanto es mas escalable.

* Se pueden configurar tareas genéricas por instancia mandando, por ejemplo, un mail al terminar de ejecutar un método

###Singleton (Nuevo en ejb 3.1)

* Solamente hay una instancia de ese bean por aplicación, parecido a un bean singleton de Spring.
* Este bean puede tener código sincronizado.
* Se necesita configurar este bean cuando inicializa y cuando se tira el servidor.
* Este bean también puede exponerse por medio de web services

### Empaquetado  de un proyecto JEE

Los ejbs que definamos para nuestra aplicación deberá ir en un archivo ejb-jar (i.e. un archivo .jar). Antes de EJB 3.1 todos los _beans_ de la aplicación (.ear) tenían que estar empaquetados en estos archivos. Como una buena parte de todas las aplicaciones Java EE contienen un front-end Web con jsp's, servlets, jsf's, librerias js, etc... y un back-end con EJB, esto significa que debe crearse un .ear que contenga a la aplicación con dos módulos: un war y un ejb-jar. Esto es una buena práctica en el sentido que se crea una separación estructural clara entre el front-end y el back-end. Pero para las aplicaciones simples resulta demasiado.



###EAR con WAR y JAR

![](http://www.dosideas.com/images/stories/java/ejb31-ear-con-war.gif)

Quedando así el directorio de la aplicación JEE 6:

![](http://snag.gy/TBLUH.jpg)


###WAR con EJB

EJB 3.1 permite empaquetar EJBs dentro de un archivo war. Las clases pueden incluirse en el directorio WEB-INF/classes o en un archivo jar dentro de WEB-INF/lib. El war puede contener como máximo un archivo ejb-jar.xml, el cual puede estar ubicado en WEB-INF/ejb-jar.xml o en el directorio META-INF/ejb-jar.xml de un archivo jar.

![](http://www.dosideas.com/images/stories/java/ejb31-war-con-jar.gif)

Quedando así el directorio de la aplicación JEE 6:

![](http://snag.gy/pqfq1.jpg)


##Reglas generales para este capítulo

* Solo es permitido definir en una clase un tipo de ejb, es decir, stateless ó stateful ó singleton.
* Debe existir un constructor sin argumentos
* No deben tener métodos __static__ ni __final__
* No es buena practica utilizar hilos dentro  de un EJB
* Recuerda que las reglas de sobre escritura de métodos se debe respetar con respeto a la especificación JAVA SE
* Una instancia de un SFSB es destruida cuando un método produce una excepción de no aplicación.
* Un SFSB no podra ser passivated si esta en una transaction.
La clase bean de sesión puede definir cero o más métodos de negocio cuyas firmas deben seguir las siguientes reglas:

1. Los nombres de los métodos pueden ser arbitrarias, pero no deben comenzar con "ejb" para evitar conflictos con los métodos de devolución de llamada utilizados por la arquitectura EJB.
1. El método de negocio debe ser declarado como público.
1. El método no debe ser declarado como final o estática.
1. Los argumentos y valores de retorno tipos para un método deben ser tipos legales de RMI / IIOP si el método corresponde a un método de negocio en la interfaz de negocio remota la sesión del bean o de la interfaz remota.
1. Los argumentos y valores de retorno tipos para un método deben ser tipos legales de JAX-WS / JAX-RPC si el método es un método de servicio Web o corresponde a un método de punto final del servicio web de la sesión del bean.
1. La lanza cláusula puede definir excepciones de aplicación arbitrarias.

Un contenedor puede utilizar la misma instancia para todos invocación de los clientes, La única garantía es que el contenedor no invocar un método en la misma instancia de múltiples hilos simultáneamente.

Un contenedor puede crear un pool de beans de SLSB y se consideranrian equivalentes, se puede recurrir a cualquier método de petición procedente de cualquier cliente en cualquiera de las instancias del pool.

Si bien **no se recomienda tener variables de instancia** de un SLSB no está prohibido hacerlo.

Consider the following stateful session bean: 
```java
@Stateful public class XBean implements XRemote{
     private String data = "A";
       //public setter and getter for data, Assume that these are also declared in XRemote interface. 
}  
Now, consider the following code in another bean that uses XBean:  

@Resource SessionContext sctx; public void processData(){
    XRemote r1 = sctx.lookup("java:module/XBean");
    XRemote r2 = sctx.lookup("java:module/XBean");
    r1.setData("B");
    // LINE 10 
    System.out.println(r1.getData()+" "+r2.getData()); 

}  
```

What will LINE 10 noted above print?
R= B A

Tenga en cuenta que para SFSB cada vez que reciba una referencia al bean, se obtiene un nuevo bean. Por lo tanto, en este caso, R1 y R2 están apuntando a dos instancias diferentes de XBean.

En el caso de SLSB cada vez que se obtiene una referencia al bean, puede potencialmente obtener una referencia a diferentes instancias (si el contenedor poolea instancias) pero si lo hace ref1.equals (REF2), siempre devolverá true con independencia de que los dos están utilizando la misma instancia o no.