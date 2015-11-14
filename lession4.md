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

Cada proveedor de servidores tiene su propia implementación de JNDI, por lo tanto, el contexto depende totalmente del servidor de aplicaciones que estemos utilizando. Esto da razón a un constructor de InitialContext que recibe como parámetro un objeto properties que configura el contexto.


la _"receta"_ para extraer un recurso en el JNDI es realizando los siguientes pasos:

1)  Iniciar el Contexto por medio de un _properties_ (Asociado al _Application Server_)

```java
Context context= new InitialContext(prop);
```

2)  Hacer _lookup_ sobre el contexto previamente instanciado

```java
Object object=context.lookUp("ejb/Ejemplo");
```

3)  Realizar el _casteo_ al objeto correspondiente

```java
EjemploEJB miEjb=(EjemploEJB)object;
```

###Sintaxis para referenciar un EJB en el JNDI


Si se quiere acceder a un EJB en un POJO dentro del mismo modulo de EJB la sintaxis del lookup puede ser de la siguiente manera:

java:module/\<bean-name\>

java:app/\<module-name\>/\<bean-name\>

Donde <module-name> se refiere al nombre del jar donde esta el EJB sin la extensión «.jar»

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

La siguiente es la tabla que resume los elementos en la sintaxis general ([ejemplo](Practica2#cliente-remoto))


java:\<type\>[/\<app-name\>]/\<module- name\>/\<bean-name\>!\<Fully-qualified-interface-name\>


<table width="644" cellspacing="0" cellpadding="4" bordercolor="#000000" border="1">
    <colgroup><col width="89">   <col width="438">   <col width="91">
    </colgroup><tbody>
        <tr valign="top">
            <td width="89">
            <p align="center"><strong>Componente </strong></p>
            </td>
            <td width="438">
            <p align="center"><strong>Descripción</strong></p>
            </td>
            <td width="91">
            <p align="center"><strong>Obligatorio</strong></p>
            </td>
        </tr>
        <tr valign="top">
            <td width="89">
            <p>app-name</p>
            </td>
            <td width="438">
            <p>El nombre de la aplicación en donde está empaquetado el bean. El valor predeterminado es el nombre del ear (sin la extensión) a menos que se especifique en el archivo application.xml</p>
            </td>
            <td width="91">
            <p>No</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="89">
            <p>module-name</p>
            </td>
            <td width="438">
            <p>El nombre del módulo en donde está empaquetado el bean. El valor predeterminado es el nombre del módulo (sin la extensión) a menos que se especifique en el archivo ejb-jar.xml</p>
            </td>
            <td width="91">
            <p>Si</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="89">
            <p>bean-name</p>
            </td>
            <td width="438">
            <p>El nombre del bean. El valor predeterminado es el nombre no calificado de la clase del Session bean, a menos que se especifique en el atributo name de la anotación Stateless / Stateful / Singleton o en el descriptor de despliegue.</p>
            </td>
            <td width="91">
            <p>Si</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="89">
            <p>Fully-qualified-interface-name</p>
            </td>
            <td width="438">
            <p>El nombre calificado para la interfaz expuesta. En el caso de una vista sin interfaz consiste en el nombre completo de la clase del bean.</p>
            </td>
            <td width="91">
            <p>Si</p>
            </td>
        </tr>
    </tbody>
</table>

Si un bean expone sólo una vista entonces el contenedor también tiene que dejar esa vista disponible no sólo bajo el nombre JNDI anterior, sino también en la siguiente ubicación:

java:global[/]//

java:app es usado por los clientes que se ejecutan en la misma aplicación que el bean destino. El nombre del módulo es opcional para módulos individuales. 

java:module es usado por los clientes que se ejecutan en el mismo módulo que el bean destino.

###Consumir un ejb por Anotación @EJB y @Resource


Para inyectar dependencias el contenedor EJB usa registro en JNDI para localizar la dependencia

__@EJB__ es la forma mas comun y facil para inyectar EJB's ([ejemplo](practica1#inyecci%C3%B3n-por-anotaci%C3%B3n))

__@Resource__ es usada tipícamente para inyectar recursos _singleton_ como sessionContext, Datasource o timerServices, pero tambien puede inyectar ejb's :disappointed_relieved:

##SessionContext Interface



###Reglas y concideraciones Generales

En ausencia de un descriptor de despliegue, la inyección @Resource no estará disponible en el contexto de nomenclatura. Por lo tanto, la llamada búsqueda arrojará un NamingException diciendo "Nombre no encontrado".

La siguiente información puede ser recuperada por un método de bean de sesión utilizando su SessionContext

* State of the current transaction.
  + It can use EJBContext.getRollbackOnly() for CMT or UserTransaction.getStatus() for BMT.
* Identity of the caller. 
  + It can use EJBContext.getCallerPrincipal().
* References to the bean's local and remote home interfaces if available.
  + getEJBHome() and getEJBLocalHome() methods are available in EJBContext.
