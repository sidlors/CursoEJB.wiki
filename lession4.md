##Objetivos a cubrir

* [Interfaces a EJB's](#que-es-un-ejb)
* [Reglas de las Interfaces EJB's](#reglas-y-caracter%C3%ADsticas-de-las-interfaces)
* [Consumir un ejb por JNDI](#tipos-de-ejb)
* [Consumir un ejb por Anotacion **@EJB**](#cuando-usar-un-ejb)


##Acceso a los EJB (Interfaces)

Todo session ejb tiene asociada una _interface_ por la  cual los clientes se podrán referir, es decir nunca** salvo el caso de una **@LocaBean** (No interface) un cliente llamara directamente al bean.



###Acceso Remoto
Sera aquella interface que anotemos con **@Remote** y que darán la posibilidad al ebj de consumir los servicios de manera remota (Según la especificación de JAVA EE 6 en JVM distintas; en la practica en realidad es fuera del .EAR)

[ver practica 2](Practica2#cliente-remoto)

[ejemplo](practica1#remote-interface)

###Acceso Local
Sera aquella interface que anotemos con **@Local**

[ejemplo](practica1#local-interface)

###Sin interface **@LocalBean** sobre la clase misma
Serán públicos aquellos métodos public y solo estarán disponibles dentro de la misma aplicación
  

##Reglas y características de las interfaces


* Se pueden combinar todas las anotaciones @Local con el @Remote y @LocalBean, el resultado sería un ejb capaz de acceder por sus interfaces remotas local o directamente instanciando desde el mismo ear al ejb. (Respetando así el patrón de diseño decorator)
* La invocación de un ejb es siempre por la interface (en caso de existir)
* La interface por default es _@LocalBean_
* Es valido desde el bean con la anotacion @Remote y/o @Local apuntar a la interface, ejemplo:

```java
import javax.ejb.Local;
import javax.ejb.LocalBean;
import javax.ejb.Remote;
import javax.ejb.Stateless;

/**
 * Session Bean implementation class SaludaEJB
 */
@Stateless
@Local(SaludaEJBLocal.class)
@Remote(SaludaEJBRemote.class)
@LocalBean
public class SaludaEJB{



    public String SaludaMeEJB(String nombre) {
        return "Hola "+nombre;
    }

}

```
### ¿JNDI?

El JNDI es un directorio que agiliza la localización de recursos dentro de un _application server_. ejemplos de recursos puede son: un datasource, una factory conection (Para envío y consumo de mensajes Queue/Topic),un ejb y que son  anotados con un nombre común dentro del directorio JNDI.

 
Su estructura es como un árbol 
![](http://snag.gy/hQhFS.jpg)

Y la forma típica de extraer un recurso es realizando los siguientes pasos:

1)  Iniciar el Contexto (Asociado al _Application Server_)
```java
Context context= new InitialContext();
```
2)  Hacer _lookup_ sobre el contexto
```java
Object object=context.lookUp("ejb/Ejemplo");
```
3)  Realizar el _casteo_ correspondiente
```java
EjemploEJB miEjb=(EjemploEJB)object;
```

###Sintaxis para referenciar un EJB en el JNDI


Si se quiere acceder a un EJB en un POJO dentro del mismo modulo de EJB la sintaxis del lookup puede ser de la siguiente manera:

java:module/\<bean-name\>

java:app/\<module-name\>/\<bean-name\>

• Donde <module-name> se refiere al nombre del jar donde 

esta el EJB sin la extensión «.jar»

```java
@Stateless

public class FooBean { ... }

FooBean foo = (FooBean) new InitialContext().lookup("java:module/FooBean");

```
Para la versión 3.1 de EJB se puede hacer una referencia global para clientes remotos. La sintaxis es la siguiente:

java:global[/\<app-name\>]/\<module- name\>/\<bean-name\>

* \<app-name\>: El nombre del EAR donde fue deployado sin extensión «.ear»

* \<module-name\>: El nombre del jar o war donde se encuentra el EJB sin extensión «.war o .jar»

* \<bean-name\>: El nombre del EJB por default toma el nombre de la clase


```java
@Stateless

public class FooBean implements Foo { ... }
```
fooejb.jar y fooapp.ear

java:global/fooapp/fooejb/FooBean


Cada proveedor de servidores tiene su propia implementación de JNDI, por lo tanto, el contexto depende totalmente del servidor de aplicaciones que estemos utilizando. Esto da razón a un constructor de InitialContext que recibe como parámetro un objeto properties que configura el contexto.

###Consumir un ejb por Anotación @EJB y @Resource


Para inyectar dependencias el contenedor EJB usa registro en JNDI para localizar la dependencia

__@EJB__ es usada tipícamente para inyectar otras dependencias

__@Resource__ es usada tipícamente para inyectar recursos _singleton_ como sessionContext, Datasource o timerServices

Desde la versión 3.0 de ejb es posible  (de una manera mucho mas fácil :disappointed_relieved:) inyectar ejb para su consumo con la anotacion @EJB:



