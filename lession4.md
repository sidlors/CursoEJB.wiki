##Objetivos a cubrir

* [Interfaces a EJB's](#que-es-un-ejb)
* [Reglas de las Interfaces EJB's](#que-es-un-ejb)
* [Consumir un ejb por Anotacion **@EJB**](#cuando-usar-un-ejb)
* [Consumir un ejb por JNDI](#tipos-de-ejb)


##Acceso a los EJB (Interfaces)

Todo session ejb tiene asociada una _interface_ por la  cual los clientes se podran referir, es decir nunca** salvo el caso de una **@LocaBean** (No interface) un cliente llamara al bean.



###Acceso Remoto
Sera aquella interface que anotemos con **@Remote**

[ejemplo](practica1#remote-interface)

###Acceso Local
Sera aquella interface que anotemos con **@Local**

[ejemplo](practica1#local-interface)

###Sin interface **@LocalBean** sobre la clase misma
Serán públicos aquellos métodos public y solo estaran disponibles dentro del mismo modulo
  

##Reglas y características de las interfaces


* Se pueden combinar el local con el remote.
* La invocacion de un ejb es siempre por la interface (en caso de existir)
* La interface por default es _LocalBean_
