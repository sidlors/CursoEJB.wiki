###Objetivos

Después de completar esta lección, usted debería ser capaz de:
* Describir Java Messaging Service (JMS) la tecnología API
* Describir los roles de los participantes en la API de JMS sistema de mensajería
* Escribir un productor de mensajes
* Escriba un navegador cola de mensajes
* Crear un consumidor synchronous message
* Haga una lista de las capacidades y limitaciones de la empresa componentes como clientes de mensajería

###JMS 

• La API de JMS se compone de un conjunto de interfaces y clases.
• Un proveedor de tecnología JMS (proveedor JMS) es un sistema de mensajería que proporciona una implementación de la API de JMS.
• Los sistemas de mensajería se utilizan normalmente para lograr una arquitectura de bajo acoplamiento en sistemas distribuidos

Cinco conceptos clave están involucrados en una solución de mensajería.

* Mensaje: Un mensaje encapsula los datos que se pasa durante la comunicación.
* Los productores de mensajes: Estas son las entidades en una solución de mensajería que generan mensajes.
* Sistema de Mensajería: Se trata de la entidad conocida a nivel mundial que se encarga de recibir y entregar mensajes.
* Destino: Esto indica la ubicación de entrega para un mensaje.
* consumidor de mensajes: Este es el destinatario final del mensaje

###Roles de los participantes dentro del sistema de mensajería
![](http://snag.gy/szFh4.jpg)

Para un servidor de aplicaciones que soportar la tecnología JMS, debe colocar los objetos administrados
(fábricas de conexiones, Queue y Topic) en el JNDI del servidor de aplicaciones. Utilice la herramienta administrativa suministrada por el servidor de aplicaciones para llevar a cabo esta tarea.

###Objetos Administrados

![](http://snag.gy/jYmES.jpg)

* Destinos: Estos son los puntos de distribución de mensajes. Destinos de recibir, mantener y distribuir mensajes. Destinos dividen en dos categorías: de _Queue_ (Cola) y _Topics_.
  + **Queue**  que implementa el protocolo de mensajería punto a punto.
  + **Topics** que implementan el protocolo de publicación / suscripción de mensajería.
* Fábricas de conexión: Estos son utilizados por un cliente de la API de JMS (cliente JMS) para crear un conexión a un destino API JMS (destino JMS)
  + ConnectionFactory: Esto funciona como una fábrica abstracta. En él se describen los tipos específicos de fábricas de conexiones en términos generalizados y unificadas.
  + QueueConnectionFactory: Esto se utiliza para establecer una conexión física a un destino de cola que se encuentra en el sistema de mensajería.
  + TopicConnectionFactory: Esto se utiliza para establecer una conexión física a un destino tema que se encuentra en el sistema de mensajería


###La Receta

1) Lookup Sobre JNDI ó Inyeccion por medio de @Resource

```java
     @Resource(mappedName="jms/ConnectionFactory")
     private ConnectionFactory connectionFactory;
```

2) Usar el objecto ConnectionFactory para crear una conexión:

```java
@Resource(mappedName="jms/ConnectionFactory")
private ConnectionFactory connectionFactory;
Connection connection = 
connectionFactory.createConnection()
```

###Clientes de mensajería


Clientes JMS las aplicaciones que producen mensajes, consumen mensajes, o ambos.

* JMS clientes envían mensajes hacia y recuperar mensajes de destinos.
* Un cliente JMS que produce mensajes es conocido como un productor de mensajes.
* Un cliente JMS que consume mensajes se conoce como un consumidor de mensajes.
* Las interacciones entre un cliente de mensajería y el sistema de mensajería se realizan en el contexto de una sesión

![](http://snag.gy/1LlXt.jpg)


1. Los contenedores pueden crear un pool con varias instancias de Messege drive beans para dar servicio al mismo destino mensaje. 
2. Las operaciones de estos casos son independientes el uno del otro. 
3. Cuando un mensaje llega a un destino de mensaje, el contenedor escoge la siguiente instancia disponible asociado a ese destino al servicio del mensaje

Los MDB **NO**

* Tiene componente remoto o interfaces de componentes locales
* Proporcionar componentes Java EE con una interfaz de cliente directo. Clientes de tecnología Java EE se comunican con un grano mediante el envío de un mensaje al destino (cola o tema) para el cual el grano es el objeto MessageListener.
* Tener la identidad del cliente visible. Ellos no tienen cliente estado conversacional. son anónima a los clientes.
* Participar en la transacción de un cliente porque no tienen ningún cliente. Transacción y seguridad contextos del remitente del mensaje no están disponibles a un bean controlado por mensajes. En consecuencia, beans controlados por mensajes deben iniciar su propia transacción y seguridad contexto