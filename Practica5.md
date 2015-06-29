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

Creating JMS Resources
First thing that we need to do is to create the JMS resources in Glassfish. I find it easiest to use the AS Admin CLI to create the server resources. For that go to the Glassfish installation directory and type in asadmin, this will open the asadmin prompt. Type in the following commands to create the JMS Resources, below is the output from my computer when I created these resources and it is also showing how to open the ASAdmin prompt.

```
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

