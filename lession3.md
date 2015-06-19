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

El archivo Deployment Descriptor XML es opcional, simplificando asi el despliegue de las aplicaciones en el  However, Java EE packaging is still clearly oriented towards strict modularization. Namely, you must create separate jar files for web and EJB modules. In a typical Java EE deployment scenario, an EAR file will contain a war archive and a separate EJB jar. Figure 1 depicts the current Java EE packaging scheme. Roughly, the idea is that the EJB jar represents "modularized" business services that are consumed by the "client" web module. While modularization is very important, the problem is that it is overkill for simple web applications where business services are unlikely to be shared across clients in multiple other Java EE modules.

![](http://snag.gy/TBLUH.jpg)


Simplified EJB packaging for web applications is aimed at addressing this issue. In the new scheme, there is no need to create a separate EJB jar module. Rather, EJBs (especially in the form of annotated POJOs) can be directly dropped into the WEB-INF/classes directory and deployed as part of the WAR. In a similar vein, the ejb-jar.xml deployment descriptor, if you happen to be using one, can be placed into the WEB-INF directory along with the web.xml file. It may also be possible to place an EJB jar into the WEB-INF/lib directory (do you think this is important?). The new packaging scheme is depicted in Figure 2.

![](http://snag.gy/pqfq1.jpg)

For me, a very interesting implication of this is that the simplified packaging scheme makes EJBs much more agnostic of the rigidly defined structure of Java EE EAR files. There is another really nice side-effect for those of us that still live in the land of occasional XML configuration and JNDI look-ups instead of 100% annotations and DI. All EJB references, resource references or environment entries defined anywhere in the WAR can now be shared. This is because the entire WAR file has only one local component environment (bound to the JNDI java:comp/env namespace). Let's say you define a data source reference in the web.xml file like so:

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