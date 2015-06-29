##Preconfiguraciones

Para esta practica sera necesario dar de alta los Objetos Administrados de JMS que vimos en la teoria, para ellos entramos ala consola de glassfish3  y ubicamos lo siguientes componentes

###

![](http://snag.gy/fV205.jpg)
![](http://snag.gy/WADse.jpg)
![](http://snag.gy/XN4Xq.jpg)
![](http://snag.gy/JDADB.jpg)


JMS on Glassfish with Standalone Client

JMS on Glassfish
The Glassfish application server has an integrated JMS provider [Open MQ](https://mq.java.net/) providing full messaging support to any applications deployed on Glassfish. Open MQ is a complete message-oriented middleware and JMS implementation.

In Glassfish we create two JMS resources to communicate using JMS messages; Connection Factories and Destination Resources. A Connection Factory is the object used by the Senders to create connections to the JMS Provider, Open MQ in our case. We can have three types of Connection Factories to establish a connection:

Queue Connection Factory: This is used to create a Queue Connection to the JMS Provider.
Topic Connection Factory: This is used to create a Topic Connection to the JMS Provider.
Connection Factory: This is generic factory object that can be used to create Queue as well as Topic connection.

A Destination Resources is the actual channel which is used by the Sender to send messages and the Consumer to receive messages. We have two types of resources:
Queue: This is for point-to-point communication.
Topic: This is for publish-subscribe communication.
All of these Connections and Resources must be created in the JMS provider. Once the infrastructure is in place we can start communicating on these channels.


Message-Driven Bean

A Message-Driven Bean (MDB) is a special Enterprise Bean that helps to process JMS Messages asynchronously. An MDB acts as a listener for JMS Messages. A JMS client have no direct access to the MDB, instead the JMS Client sends a message to a JMS Resource (Queue or Topic) and at the other end of that resources an MDB listening on that resources will process the message.

In this post I will be creating the JMS Resources in Glassfish and the MDBs that will be listening to these resources and will deploy these MDBs in Glassfish. After that we will create standalone JMS Client and send messages to these MDBs using JMS Connections. We will do that for both a Queue and a Topic.

JMS Queue Messaging.
In the first part we will be creating a Queue in Glassfish and then we will create a MDB listening to that Queue. After that we will create a stand-alone client that will send a JMS Message to the Message Queue.

Creating JMS Resources
First thing that we need to do is to create the JMS resources in Glassfish. I find it easiest to use the AS Admin CLI to create the server resources. For that go to the Glassfish installation directory and type in asadmin, this will open the asadmin prompt. Type in the following commands to create the JMS Resources, below is the output from my computer when I created these resources and it is also showing how to open the ASAdmin prompt.