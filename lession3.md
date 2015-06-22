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

* Cuando necesitas manejar [transacciones*]()

* Cuando el servicio es accedido por diferentes tipos de clientes gracias a sus [interfaces locales y remotas]().

* Cuando quieres delegar la gestión de la concurrencia.

* Cuando requieres seguridad.

* Cuando requieres portabilidad. __Es posible exponer ciertos ejb's como un web services, ejb singleton, ejb MDB y ejb Stateless pueden ser expuestos como web services, solo Stateful no puede ser expuesto  como un servicio web__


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

Empaquetado de EJB simplificado

Un archivo ejb-jar es un módulo que empaqueta EJBs. Antes de EJB 3.1 todos los beans tenían que estar empaquetados en estos archivos. Como una buena parte de todas las aplicaciones Java EE contienen un front-end web y un back-end con EJB, esto significa que debe crearse un ear que contenga a la aplicación con dos módulos: un war y un ejb-jar. Esto es una buena práctica en el sentido que se crea una separación estructural clara entre el front-end y el back-end. Pero para las aplicaciones simples resulta demasiado.

EAR con WAR y JAR

EJB 3.1 permite empaquetar EJBs dentro de un archivo war. Las clases pueden incluirse en el directorio WEB-INF/classes o en un archivo jar dentro de WEB-INF/lib. El war puede contener como máximo un archivo ejb-jar.xml, el cual puede estar ubicado en WEB-INF/ejb-jar.xml o en el directorio META-INF/ejb-jar.xml de un archivo jar.

![](http://snag.gy/TBLUH.jpg)

WAR con EJB

Cabe destacar que este empaquetado simplificado sólo debería usarse en aplicaciones simples. El resto de las aplicaciones se verá 

![](http://snag.gy/pqfq1.jpg)



<resource-ref> <description>My data source</description> <res-ref-name>jdbc/mydb</res-ref-name> <res-type>javax.sql.DataSource</res-type> <res-auth>Container</res-auth> </resource-ref>
You can now do a lookup like the following not only in web container components like Servlets but also inside EJBs packaged inside the WAR:

// Looking up my data source. DataSource ds = (DataSource) envCtx.lookup("java:comp/env/jdbc/mydb");
What are your thoughts on this? There is one more reason I really like the simplified packaging enhancement—it goes hand-in-hand with EJB Lite. EJB Lite is a very minimal sub-set of EJB features designed for use in stripped-down applications. I'll talk more about EJB Lite in a later article in the series. One interesting possibility is that many vendors will likely start implementing EJB Lite on top of Servlet containers like Tomcat or Jetty, with EJBs directly deployable to WAR files, completely by-passing Java EE EARs. I see JBoss AS Express, GlassFish Express or Tomcat+OpenEJB as possibilities that are difficult to ignore, especially given Java EE 6 Profiles. What do you think of these possibilities?

##Reglas generales para este capítulo

* Solo es permitido definir en una clase un tipo de ejb, es decir, stateless ó stateful ó singleton.
* Debe existir un constructor sin argumentos
* No deben tener métodos __static__ ni __final__
* No es buena practica utilizar hilos dentro  de un EJB
* Recuerda que las reglas de sobre escritura de métodos se debe respetar con respeto a la especificación JAVA SE