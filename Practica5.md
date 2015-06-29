##JMS Glassfish con un cliente Standalone

Glassfish tiene un proveedor [Open MQ](https://mq.java.net/)  integrado que proporciona soporte de mensajería full para las aplicaciones desplegadas en Glassfish. Open MQ es un middleware orientado a mensajes completa e implementación de JMS.

###Preconfiguraciones

0) Para esta practica sera necesario dar de alta los Objetos Administrados de JMS que vimos en la teoria, para ellos entramos ala consola de glassfish3  y ubicamos lo siguientes componentes

Adicionalmente vamos a descargar [QBrowser](http://sourceforge.net/projects/qbrowserv2/) una pequeña herramienta para monitoriar colas de mensajes en GF

###Consola de  administración de Glassfish


```
Microsoft Windows [Version 6.1.7601]
Copyright (c) 2009 Microsoft Corporation.  All rights reserved.
 
C:\Users\user>cd \glassfish\glassfish\bin
 
C:\glassfish\glassfish\bin>asadmin
Use "exit" to exit and "help" for online help.
asadmin> create-jms-resource --restype javax.jms.Queue TestQueue
Administered object TestQueue created.
Command create-jms-resource executed successfully.
asadmin> create-jms-resource --restype javax.jms.QueueConnectionFactory TestQueueConnectionFactory
Connector resource TestQueueConnectionFactory created.
Command create-jms-resource executed successfully.
asadmin>
```
Acabamos de crear una JMS Queue QueueConnectionFactory en nuestro Glassfish. 

###Nuevo Arquetipo

1)  De nuestra practica 3 lo vamos a tomar como un nuevo arquetipo (ya tiene el modulo jee-api) 

```
$> C:\Users\user\PracticasEJB\CursoEJB\05-AdvanceSB\practica3-ear
$> mvn archetype:create-from-project -Darchetype.filteredExtensions=java
$> cd target/generated-sources/archetype/
$> mvn install
```

Listo un arquetipo con el modulo jee-api ya esta creado

```
$> cd C:\Users\juanmanuel\PracticasEJB\CursoEJB\09-Messaging\
$> mvn archetype:generate -DarchetypeCatalog=local
```
Vamos a elegir la opcion 2, con los siguientes properties:

```
$> Define value for property 'groupId': : mx.certificatic.curso.ejb.practicas
Define value for property 'artifactId': : practica5-jms
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.curso.ejb.practicas: :
```

###MDB (Consumer-Client)


2)  Ahora tenemos que crear un MDB que va a escuchar esta cola para cualquier mensaje entrante. Todo lo que necesitamos hacer es crear una clase que implemente _MessageListener_ e implementar el método _onMessage()_ de MessageListener. También es necesario utilizar la anotación _@MessageDriven_ con los properties que parametrizan  los recursos del que MDB está escuchando.

```java
package mx.certificatic.curso.ejb.practica5.mdb;
 
import javax.ejb.ActivationConfigProperty;
import javax.ejb.MessageDriven;
import javax.jms.Message;
import javax.jms.MessageListener;
import javax.jms.TextMessage;
 
/**
 * Message-Driven Bean implementation class for: TestMdb
 */
@MessageDriven(
  activationConfig = { 
    @ActivationConfigProperty(propertyName = "destinationType", propertyValue = "javax.jms.Queue"), 
    @ActivationConfigProperty(propertyName = "destination", propertyValue = "TestQueue")}, 
  mappedName = "TestQueue")
public class TestQueueMdb implements MessageListener {
 
 /**
  * @see MessageListener#onMessage(Message)
  */
 public void onMessage(Message message) {
   
  try {
   message.acknowledge();
  } catch (Exception e) {
   e.printStackTrace();
  }
       
  TextMessage txtMessage = (TextMessage) message;
 
  try {
   System.out.println(txtMessage.getText());
  } catch (Exception e) {
   e.printStackTrace();
  }
 }
}
```

En la anotación @MessageDriven tenemos que configurar 2 properties **destinationType** and **destination**, adicionalmente vamos a configurar la propiedad _mappedName_ en la que vamos a decirle a JNDI como vamos a llamar a este recurso.

Cuando se despliega estevMDB en el servidor Glassfish, este empezar a escuchar la testQueue. Tan pronto como llega un mensaje en el testQueue, ejecutará el método onMessage de este bean. En este método recibe el mensaje y procesa el mensaje. Ppr simplicidad, vamos usar el TextMessage, pero puede utilizar los tipos de mensajes que vimos en la leccion. simplemente extraemos el texto del objeto __TextMessage__ e imprimimos en la consola.


###Producer Client

3)  Ahora tenemos que crear un cliente JMS que enviará un mensaje a esta cola para ver esto en acción.


Creamos un proyecto nuevo Maven, como el siguiente

![](http://snag.gy/t5uO9.jpg)

copiamos en dicho proyecto el siguiente código


```java
package mx.certificatic.curso.ejb.practica5.jms.client;
 
import java.util.Properties;
 
import javax.jms.Connection;
import javax.jms.DeliveryMode;
import javax.jms.MessageProducer;
import javax.jms.Queue;
import javax.jms.QueueConnectionFactory;
import javax.jms.Session;
import javax.jms.TextMessage;
import javax.naming.Context;
import javax.naming.InitialContext;
 
public class TestJMSQueue {
  
 public static void main(String a[]) throws Exception {
   
  // Commands to create Queue 
  // asadmin --port 4848 create-jms-resource --restype javax.jms.Queue TestQueue
  // asadmin --port 4848 create-jms-resource --restype javax.jms.QueueConnectionFactory TestQueueConnectionFactory
   
  String msg = "Hello from remote JMS Client";
   
  TestJMSQueue test = new TestJMSQueue();
   
  System.out.println("==============================");
  System.out.println("Sending message to Queue");
  System.out.println("==============================");
  System.out.println();
  test.sendMessage2Queue(msg);
  System.out.println();
  System.out.println("==============================");
  System.exit(0);
 }
  
 private void sendMessage2Queue(String msg) throws Exception{
   
  // Provide the details of remote JMS Client
  Properties props = new Properties();
  props.put(Context.PROVIDER_URL, "mq://localhost:7676");
   
  // Create the initial context for remote JMS server
  InitialContext cntxt = new InitialContext(props);
  System.out.println("Context Created");
   
  // JNDI Lookup for QueueConnectionFactory in remote JMS Provider
  QueueConnectionFactory qFactory = (QueueConnectionFactory)cntxt.lookup("TestQueueConnectionFactory");
   
  // Create a Connection from QueueConnectionFactory
  Connection connection = qFactory.createConnection();
  System.out.println("Connection established with JMS Provide ");
   
  // Initialise the communication session 
  Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);
   
  // Create the message
  TextMessage message = session.createTextMessage();
  message.setJMSDeliveryMode(DeliveryMode.NON_PERSISTENT);
  message.setText(msg);
   
  // JNDI Lookup for the Queue in remote JMS Provider
  Queue queue = (Queue)cntxt.lookup("TestQueue");
   
  // Create the MessageProducer for this communication 
  // Session on the Queue we have
  MessageProducer mp = session.createProducer(queue);
   
  // Send the message to Queue
  mp.send(message);
  System.out.println("Message Sent: " + msg);
   
  // Make sure all the resources are released 
  mp.close();
  session.close();
  cntxt.close();
   
 }
  
}
```
Y agregammos la libreria de glassfish

![](http://snag.gy/rR3Y5.jpg)

Este productor JMS utiliza JNDI para buscar los recursos JMS en el proveedor de JMS. 


__________________________________________________

>Via properties pasado como parámetros al InitialContext proporcionamos la URL del proveedor de JMS con el nombre del servidor y el puerto en el que el proveedor de JMS escucha para las conexiones. 

>Si el cliente JMS se ejecuta en la misma JVM como proveedor de JMS, entonces no hay necesidad de proporcionar propiedades adicionales al InitialContext y debería funcionar sin problemas. 

>Lo primero que tenemos que hacer es conseguir un QueueConnectionFactory utilizando el nombre JNDI y crear una conexión con el ConnectionFactory. Entonces tenemos que inicializar una sesión en la conexión, que es donde se especifica la transacción y acknowledgeMode para esta sesión, no estoy utilizando la transacción, por lo que es falso, y el modo de transacción es AUTO_ACKNOWLEDGE. Ahora usted puede crear un mensaje para esta sesión. Una vez que haya creado correctamente el mensaje JMS entonces usted necesita para enviarlo a un recurso. Una vez más es necesario utilizar la búsqueda JNDI para encontrar la cola. 

>Haciendo uso de un MessageProducer de la cola enviamos un mensaje a esta cola. Después de enviar el mensaje es el momento para liberar los recursos.

_________________________________________________________

Corremos la clase con el main TestJMSQueue

```java
==============================
Sending message to Queue
==============================

Context Created
jun 29, 2015 12:22:19 AM org.hibernate.validator.internal.util.Version <clinit>
INFO: HV000001: Hibernate Validator 4.3.0.Final
jun 29, 2015 12:22:19 AM com.sun.messaging.jms.ra.ResourceAdapter start
INFORMACIÓN: MQJMSRA_RA1101: GlassFish MQ JMS Resource Adapter: Version:  4.5.2 Patch 1  (Build 3-d) Compile:  Thu Jun  7 10:46:15 PDT 2012
jun 29, 2015 12:22:19 AM com.sun.messaging.jms.ra.ResourceAdapter start
INFORMACIÓN: MQJMSRA_RA1101: GlassFish MQ JMS Resource Adapter starting: broker is REMOTE, connection mode is TCP
jun 29, 2015 12:22:19 AM com.sun.messaging.jms.ra.ResourceAdapter start
INFORMACIÓN: MQJMSRA_RA1101: GlassFish MQ JMS Resource Adapter Started:REMOTE
Connection established with JMS Provide 
Message Sent: Hello from remote JMS Client

==============================
```
Esto indica que un mensaje fue entregado a la cola



5)  Abrimos QBrowser con la conexión a nuestro GlassFish

![](http://snag.gy/WRxdv.jpg)

6) Y ahora Vamos ha hacer un deploy de nuestra practica5-jms en Glassfish, para esto el mensaje ya esta en la cola y espera algún MDB que lo consuma.


Unos segundos despues del deploy un mensaje debemos ver en la consola de escritura de GF:
>Información: Hello from remote JMS Client

Y si regresamos a QBrowser El mensaje desapareció!!

