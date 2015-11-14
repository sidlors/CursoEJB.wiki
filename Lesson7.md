###Objetivos

Después de completar esta lección, usted debería ser capaz de:
* Describir Java Messaging Service (JMS) la tecnología API
* Describir los roles de los participantes en la API de JMS sistema de mensajería
* Escribir un productor de mensajes
* Escriba un navegador cola de mensajes
* Crear un consumidor synchronous message
* Haga una lista de las capacidades y limitaciones de la empresa componentes como clientes de mensajería

______________________________________

###JMS 

* La API de JMS se compone de un conjunto de interfaces y clases.
* La comunicación entre un cliente y un MDB siempre se produce mediante JMS.
* JEE 6 implementa JMS 1.1
* Un proveedor de tecnología JMS (proveedor JMS) es un sistema de mensajería que proporciona una implementación de la API de JMS(También se les llaman Brokers): MQseries de IBM, Jboss MQ, sonicMQ...[etc](http://www.theserverside.com/matrix) 
* Los sistemas de mensajería se utilizan normalmente para lograr una arquitectura de bajo acoplamiento en sistemas distribuidos

Cinco conceptos clave están involucrados en una solución de mensajería.

* Sistema de Mensajería: Se trata de la entidad conocida a nivel mundial que se encarga de recibir y entregar mensajes. [Java Message Oriented Middleware (MOM)](https://en.wikipedia.org/wiki/Message_oriented_middleware)
* [Mensaje](#mensaje): Un mensaje encapsula los datos que se pasa durante la comunicación.
* [Los productores de mensajes](#la-receta-para-enviar-mensajes-a-un-destino): Estas son las entidades en una solución de mensajería que generan mensajes.
* [Destino](#queue): Esto indica la ubicación de entrega para un mensaje.
* [Consumidor de mensajes](#mdb): Este es el destinatario final del mensaje

###Roles de los participantes dentro del sistema de mensajería
![](http://snag.gy/szFh4.jpg)

Para un servidor de aplicaciones que soportar la tecnología JMS, debe colocar los objetos administrados
(fábricas de conexiones, Queue y Topic) en el JNDI del servidor de aplicaciones. Utilice la herramienta administrativa suministrada por el servidor de aplicaciones para llevar a cabo esta tarea.
_________________

###Objetos Administrados

![](http://snag.gy/jYmES.jpg)

* Destinos: Estos son los puntos de distribución de mensajes. Destinos de recibir, mantener y distribuir mensajes. Destinos dividen en dos categorías: de _Queue_ (Cola) y _Topics_.
  + **Queue**  que implementa el protocolo de mensajería punto a punto.
  + **Topics** que implementan el protocolo de publicación / suscripción de mensajería.
* Fábricas de conexión: Estos son utilizados por un cliente de la API de JMS (cliente JMS) para crear un conexión a un destino API JMS (destino JMS)
  + ConnectionFactory: Esto funciona como una fábrica abstracta. En él se describen los tipos específicos de fábricas de conexiones en términos generalizados y unificadas.
  + QueueConnectionFactory: Esto se utiliza para establecer una conexión física a un destino de cola que se encuentra en el sistema de mensajería.
  + TopicConnectionFactory: Esto se utiliza para establecer una conexión física a un destino tema que se encuentra en el sistema de mensajería

_________________

###La Receta para enviar mensajes a un destino


![](http://snag.gy/kFSDe.jpg)

1) Lookup Sobre JNDI ó Inyeccion por medio de @Resource para obtener una instancia _connectionFactory_

```java
     @Resource(mappedName="jms/ConnectionFactory")
     private ConnectionFactory connectionFactory;
```

Fábricas de conexión son utilizados por un cliente JMS para crear una conexión a un destino JMS Una conexión es una representación de una conexión física a la implementación de JMS subyacente. 
* El API JMS define tres tipos de fábricas de conexiones: 
  - ConnectionFactory Esto funciona como una fábrica abstracta. En él se describen los tipos específicos de
fábricas de conexiones en términos generalizados y unificadas
  - QueueConnectionFactory Esto se utiliza para establecer una conexión física a un destino de cola que se encuentra en el sistema de mensajería
  - TopicConnectionFactory Esto se utiliza para establecer una conexión física a un destino tema que se encuentra en el sistema de mensajería

Recuperar una fábrica de conexiones es tan simple como incluir la anotación para la inyección de dependencia.

>@Resource(mappedName="jms/ConnectionFactory")
private ConnectionFactory connectionFactory;

2) Usar el objecto ConnectionFactory para crear una conexión:

```java
@Resource(mappedName="jms/ConnectionFactory")
private ConnectionFactory connectionFactory;
Connection connection = 
connectionFactory.createConnection()
```

3) Una sesión es un contexto de un único subproceso que se utiliza para producir y consumir mensajes.

* Sesiones tienen una vida útil que encapsula la interacción entre:
   - El productor de mensajes y el sistema de mensajería
   - El consumidor de mensajes y el sistema de mensajería
* Una sesión puede apoyar las operaciones transaccionales, lo que le permite agrupar un conjunto de mensaje envía o recibe como una operación atómica.
* Después de crear un objeto de conexión, lo usa para crear una sesión:
```java
Session session = connection.createSession (falso,Session.AUTO_ACKNOWLEDGE);
```

El primer argumento especificado en la llamada createSession denota si la sesión es tramitado. Si una sesión se tramita (verdadero), no se enviarán los mensajes hasta que cierre la sesión. Si la sesión no se tramita (falso), los mensajes se envían inmediatamente.

El segundo argumento especifica el modo de acuse de recibo. Tres posibles métodos reconocer se puede utilizar para especificar cómo la sesión maneja mensaje de confirmación.
   * Session.AUTO_ACKNOWLEDGE: El JMS-provider notifica automáticamente de recibido.

notifica automáticamente de recibido.
* Session.CLIENT_ACKNOWLEDGE: Un cliente reconoce un mensaje llamando al mensaje reconocer método.
* Session.DUPS_OK_ACKNOWLEDGE: Duplicates okay acknowledgement, el JMS-provider no notifica, por lo que el mensaje se puede mandar mas de una vez.

###Mensaje

![](http://snag.gy/zEuhh.jpg)

Las tres características siguientes se aplican a los mensajes:

* El encabezado contiene información estándar para identificar y encaminar un mensaje.
* Propiedades proporcionan un mecanismo para la clasificación de los mensajes.
  - Las propiedades son pares nombre-valor.
  - Puede configurar o leer el valor de cualquier propiedad.
  - Se puede personalizar la lista de propiedades mediante la adición de un par nombre-valor.
  - Propiedades permiten destinos para filtrar mensajes basándose en los valores de propiedad.
  - Propiedades también proporcionan interoperabilidad con algunos proveedores de servicios de mensajes.
* El cuerpo contiene el mensaje real en uno de varios formatos estándar

>**Buenas Practicas** Se recomienda que se envié un JSON en String para mejorar el rendimiento y cuidar no enviar una gran cantidad de objetos en el mensaje

_________________
###Clientes de mensajería


Clientes JMS las aplicaciones que producen mensajes, consumen mensajes, o ambos.

* JMS clientes envían mensajes hacia y recuperar mensajes de destinos.
* Un cliente JMS que produce mensajes es conocido como un productor de mensajes.
* Un cliente JMS que consume mensajes se conoce como un consumidor de mensajes.
* Las interacciones entre un cliente de mensajería y el sistema de mensajería se realizan en el contexto de una sesión

![](http://snag.gy/1LlXt.jpg)

###Queue 

![](http://snag.gy/2QnUE.jpg)


* Colas adoptan una estrategia de entrega persistente. 
  + Esto significa que un mensaje entregado a la cola será retenido en la cola hasta que se consume.
  + La cola elimina un mensaje una vez que ha recibido el reconocimiento del éxito el procesamiento por parte del consumidor mensaje o una vez que el mensaje haya expirado.
* No hay dependencias temporales entre el emisor y el receptor.
  + Un receptor recibe todos los mensajes que se enviaron a la cola, incluso los que eran enviado antes de la creación del receptor.

Una cola de mensajes puede tener varios consumidores. Cuando un consumidor consume un mensaje de la cola, el mensaje se marca como consumido. Otros consumidores no pueden consumir la misma mensaje después de que se consume por uno.

###Topic Queue

![](http://snag.gy/Mq2IC.jpg)

* Un Topic puede tener varios consumidores. Normalmente hay una relación de uno a varios entre el mensaje y el consumidor. En otras palabras, cualquier mensaje solo será manejado por cero, uno, o muchos consumidores.
* Los productores de mensajes publican mensajes a un topic.
* El topic retiene los mensajes hasta que los mensajes se distribuyen a **todos** los consumidores.
* Existe una dependencia temporal entre los editores y suscriptores. Es decir, los suscriptores no reciben los mensajes que se enviaron antes de su suscripción al tema o mientras que el abonado está inactiva.
* La API de JMS apoya el concepto de un suscriptor duradero. Un topic retiene todos los mensajes de posterior entrega a los suscriptores inactivo duraderos


```java
package com.example;

import java.io.IOException;
import javax.annotation.Resource;
import javax.jms.*;
import javax.servlet.*;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

 @WebServlet("/JMSAddServlet")
 public class JMSAddServlet extends HttpServlet {
	 
			 @Resource(mappedName = "jms/myQueueFactory")
			 javax.jms.QueueConnectionFactory queueConnectionFactory;
			 @Resource(mappedName = "jms/myQueue")
			 javax.jms.Queue queue;
			 
			 protected void processRequest(HttpServletRequest request, HttpServletResponse response)throws ServletException, IOException {

					 String text = request.getParameter("text");
					 try {
						 Connection connection = 
						 queueConnectionFactory.createConnection();
						 Session session = connection.createSession(false,  Session.AUTO_ACKNOWLEDGE);

						 TextMessage message = session.createTextMessage(text);
						 MessageProducer producer = session.createProducer(queue);
						 producer.send(message);

						 producer.close();
						 session.close();
						 connection.close();
						 response.sendRedirect("JMSListServlet");

					 } catch (JMSException ex) {
						 request.setAttribute("exception", ex);
						 RequestDispatcher dispatcher = 
						 request.getRequestDispatcher("jms_error.jsp");
						 dispatcher.forward(request, response);
					 }
			 }
 // doGet and doPost appear here ...
 }
```


__________________________________________
###MDB

Son ejb`s que pueden **consumir** mensajes asíncronos.


###Crear un MDB

Para crear una clase bean controlado por mensajes, realizar los dos pasos siguientes:
  1. Implementar la clase del bean controlado por mensajes.
  2. Configure el bean controlado por mensajes. El MDB será anotado con @MessageDriven.
Pasos para crear un bean controlado por mensajes:
   + 2.1 Cree una clase que implementa la interfaz javax.jms.MessageListener.
   + 2.2 La interface MessageListener  declara un solo método, **onMessage(Mensaje m)**. Este método es el método de "notificación" que JMS invoca.
  3. Opcionalmente, puede inyección por @Resource para obtener una instancia MessageDrivenContext.
  4. Incluir un constructor público  vacío sin argumentos.
  5. No definir un método finalize.


```java
 import javax.ejb.*;
 import javax.jms.*;
 import javax.annotation.*;

 @MessageDriven(mappedName = "jms/myQueue", activationConfig = {
               @ActivationConfigProperty(propertyName = "destinationType",
               propertyValue = "javax.jms.Queue")
 })
 public class MessageBean {

 @Resource private MessageDrivenContext mdc;

 public MessageBean() { } // constructor

 @PostConstruct void obtainResources() { }

 @PreDestroy void releaseResources() { }

 public void onMessage(Message inMessage) { }
 }
```

Los MDB **NO**

* Tiene componente remoto o interfaces de componentes locales
* Proveen componentes Java EE con una interfaz de cliente directo. Clientes de tecnología Java EE se comunican con un bean mediante el envío de un mensaje al destino (cola o topic) para el cual el bean es el implementador del MessageListener.
* Ellos no tienen estado conversacional con el cliente. para los clientes ellos son anónima.
* No Participan en la transacción de un cliente porque no tienen ningún cliente. los contextos de transacción y seguridad del remitente del mensaje no están disponibles a un MDB. En consecuencia, **los MDB deben iniciar su propia transacción y seguridad contexto.**


###Ciclo de vida

![](http://snag.gy/QTllx.jpg)



1. Los contenedores pueden crear un pool con varias instancias de Messege drive beans para dar servicio al mismo destino mensaje. 
2. Las operaciones de estos casos son independientes el uno del otro. 
3. Cuando un mensaje llega a un destino de mensaje, el contenedor escoge la siguiente instancia disponible asociado a ese destino al servicio del mensaje

_________________
##Reglas y consideraciones generales

* El cliente no puede acceder a los metodos del MDB.
* El contenedor puede crear varias instancias y puede utilizar diferentes instancias para procesar varios mensajes al mismo tiempo.
* Cuando creamos una session al destimo JMS le especificamos si es transaccional o no
* El metodo Listener no puede arrojar RuntimeExceptions
* En un interceptor callback de postContruct no tiene una contexto de seguridad ni transaccionalidad especifico, ademas el metodo postconstruct se ejecuta antes de ejecutarse el Metodo Listener
* El metodo del MDB (onMessage) **NO puede** lanzar Excepciones checadas (extends Exception y derivados)
* La instancia MDB que atiende el recibo de un mensaje es desacartado cuando
   + El metodo Listener Lanza una Excepcion de Sistema
   + En general cuando un metodo, de negocio o callback o timeCallback lanza una RuntimeException que no es de aplicacion
   + Cuando se usa la demarcacion BMT y se inicia una transaccion, llegando al return del metodo sin haber dado commit o rollback a la transaccion.
* Es possible que el metodo remove() no sea llamado en todas lasintancias del bean

Por ejemplo en caso de una caída del servidor o si una excepción del sistema es lanzada desde el método de instancia en el contenedor no se llamaría al método remove(). (otra nota: el método PreDestroy no se llama si tiempo de espera se produce cuando se pasiva stateful bean de sesión)

Concideremos el siguiente codigo en un MDB

```java

public void myBeanMethod() {       
... 
    UserTransaction ut = ejbContext.getUserTransaction();
    ut.begin();
    stmt.executeUpdate(query1);
    queueSender.send(message); //sends a message to a queue Q1. 
    ut.rollback();       
... 
 }
```

Observa que el método indicado en el bean de hace rollback de la transacción. En este caso el envío del mensaje es una parte de la transacción de myBean. Por lo tanto, ya que deshace la transacción, no se enviará el mensaje.

El mensaje no será entregado o re entregado al MDB porque nunca fue enviado. Los cambios de base de datos realizadas por myBean no hacen commit porque la transacción hace rollback.

