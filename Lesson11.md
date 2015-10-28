##Seguridad en JEE 6

En la EE 6 los conceptos de seguridad son los siguientes

* Transporte de Protección de Datos
  - Se garantiza la confidencialidad e integridad de la información que se transporta a través de la red.
  - Sistemas utilizan una combinación de intercambio de certificados y cifrado para lograr esta seguridad.

* Identificación de llamada y autenticación
  - Es el proceso de verificación de la identidad de los usuarios y asegurándose de que son quienes dicen que son.
  - La mayoría de los sistemas utilizan intercambios de contraseñas, certificados de cliente, o compendios para esta tarea.

* Acceso Implementación de Control de Recursos
  - Se determina quién puede hacer qué.
  - La autorización es el proceso de asignación de permisos para usuarios autenticados


###Caracteristicas

La siguiente lista resume las características de seguridad de Java EE:

* No contiene referencia a la infraestructura de seguridad real. Esto hace que la aplicación sea portátil.
* Puede utilizar los controles de autorización declarativos o programáticos
* Asigna la política de seguridad para el dominio de seguridad de destino. Esto se realiza en una aplicación de manera específica del servidor.
* Proporciona seguridad de extremo a extremo. De extremo a extremo la seguridad significa que si las credenciales de seguridad son reunido en una parte de la aplicación, que estén disponibles para las otras partes. por
ejemplo, si un usuario está utilizando un navegador web para interactuar con una aplicación basada en servlet
y la aplicación servlet llama beans enterprise, todos los componentes (servlets y enterprise beans) que se invocan en una interacción con el usuario particular, ven el mismo usuario

![](http://snag.gy/W1Tef.jpg)

###Identidades en JEE

* Principal
  - Es un usuario autenticado en el dominio de seguridad de Java EE
  - Es una entidad identificada por el uso de un nombre principal y autenticado por un protocolo de autenticación
![](http://snag.gy/JqmiK.jpg)
* Roles
  - Son un grupo de Principal que comparten un conjunto común de permisos
  - Han predefinido requisitos de credenciales asociadas con ellos
  - Son administrados con el uso de herramientas suministrados por el vendor del *application Server*
![](http://snag.gy/Lnlj7.jpg)

Metodos de Autenticacion:

![](http://snag.gy/07Vau.jpg)

* [Por formulario](https://gishak.wordpress.com/2012/03/24/java-series-autenticacion-y-autorizacion-en-j2ee-con-glassfish/)


![](http://snag.gy/7y2L6.jpg)

###Arquitectura

El contenedor web funje como la puerta al contenedor EJB, esta puerta realiza la autenticación y propaga el sujeto autenticado a contenedor EJB. El contenedor EJB a continuación realiza la autorización previa para permitir que la invocación EJB pase (Autorizacion).

Cuando se accede al contenedor EJB por un cliente no web, el contenedor EJB sí realiza la autenticación y autorización de las credenciales recogidos y proporcionados por el CAC. Contenedores Web y EJB albergan diferentes conjuntos de recursos y por lo tanto cada uno de ellos tiene su mecanismo de autorización por separado adecuado para sus componentes desplegados

![Security.pdf Dzone]()

Cada aplicación Java EE pueden consistir de múltiples módulos como se muestra  Cada uno de estos módulos puede tener cero o más descriptores de despliegue que puede contener diferente tipos de configuración para los componentes de la aplicación (JSP, Servlets, EJB, Etc.) incluyendo pero no limitado a sus descripciones de seguridad.

![Security.pdf Dzone]()

Se muestra estos archivos y su ubicación. Aunque todos el vendedor implementación específica descriptores están en formato XML que no es un requisito.

![Security.pdf Dzone]()


* Hay muchas capas de seguridad que se pueden implementar en una aplicación JEE
* Para entender como se maneja la seguridad en EJB 3.1 debemos tener contexto de la seguridad en todas las capas de JEE 

![](http://snag.gy/bTU15.jpg)



###JSE/JEE-   Security

* JAAS: Es el estándar que proporciona java para el manejo de seguridad en JSE, aunque es estándar su  implementación es difícil y engorrosa.
* Con JAAS puedes restringir el acceso a crear archivos, sockets, apis.. Etc
* JACC: Es el estándar para la seguridad en aplicaciones JEE, donde podemos encontrar los permisos por roles 
que utilizan los EJB desde la versión JEE 1.3 

###El esquema general en las capas de JEE 6

El proceso de autenticación tiene dos fases:

* El establecimiento de identidades de usuario
  - Requiere que los usuarios de una aplicación sean conocidos de antemano para el sistema de seguridad(Dentro del Reino)
* Autenticación de un *caller* contra la identidad establecida
  - Se realiza utilizando los datos de entrada suministrados por *el que llama* (**caller**) en contra de las credenciales del correspondiente principal almacenados en la infraestructura de seguridad.

![](http://snag.gy/yjTAv.jpg)

* Hay de 2 tipos: declarativa y programática
![](http://snag.gy/5mSei.jpg)

* La seguridad en la capa de EJB no autentica solo autoriza

* Se pueden utilizar anotaciones o el descriptor de despliegue

* Se usan «Roles» para poder decir «QUIEN» puede llamar «QUE»
* **@DeclareRoles** , **@RolesAllowed**, **@RunAs**, **@PermitAll**, **@DenyAll**.



##EJB – Seguridad Declarativa

###@DeclareRoles 

* Solo se puede usar a nivel de clase
* Declara los roles permitidos en la aplicación

```java
@Stateless
@DeclareRoles({"A","B","C"})
public class EjemploSessionBean
```

###@RolesAllowed

* Se puede utilizar a nivel de clase o método
* Define y declara los roles que pueden utilizarse para ejecutar un método
* RolesAllowed y DeclareRoles  pueden convivir
* «Deployment Descriptor» > RolesAllowed 

A nivel de clase:

```java
@RolesAllowed({"A","B","C"})
public class EjemploSessionBean{
...
}

A nivel de método:

...java
@RolesAllowed({"A","B"})
public String saludoEjb() throw new UnsupportedOpera{
}
```

###Desventajas

* Desgraciadamente la configuración de la seguridad a nivel del contenedor depende totalmente del proveedor de servidor de aplicaciones

* Esto significa que aunque nosotros declaremos los roles con **@DeclareRoles**  o **@RolesAllowed**, necesitamos  mapearlos en el servidor. 


![](http://snag.gy/qPpPM.jpg)


* Para poder iniciar los llamados a métodos por roles se necesita de un cliente que se autentique y propague los roles de seguridad
* Esta parte le compete por completo a JEE no a la capa de EJB
* Esta seguridad esta basada en JNDI con credenciales o un cliente web(servlet) con los roles mapeados y credenciales
* Por lo que configurar un cliente también depende totalmente del proveedor de servidor de aplicaciones

![](http://snag.gy/ADt8x.jpg)

* Mapear los roles en glassfish-web.xml 
* Este archivo se encuentra en la WAR

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE glassfish-web-app PUBLIC "-//GlassFish.org//DTD GlassFish Application Server 3.1 Servlet 3.0//EN" "http://glassfish.org/dtds/glassfish-web-app_3_0-1.dtd">
<glassfish-web-app error-url="">
  <security-role-mapping>
    <role-name>oro</role-name>
    <principal-name>admin</principal-name>
  </security-role-mapping>
...
</glassfish-web-app>
```

###@RunAs

* ¿ Se pueden llamar EJB con roles desde otro EJB sin pasar por autenticación?
* La anotación @RunAs nos permite inicializar la propagación de los «roles» con un «rol» especifico

![](http://snag.gy/R5g3j.jpg)

###@PermitAll & @DenyAll

* @PermitAll se puede usar a nivel de clase o método, permite que el método o ejb pueda ser accesado por  cualquier rol, PermitAll > RolesAllowed 
* @DenyAll, no se pude accesar por ningún rol a los métodos marcador por esta anotación
* Un método normal de ejb sin seguridad se dice que es un «uncheked method» que se comporta como un PermitAll 


##EJB –  Seguridad «Programática» 

* El programador puede utilizar el modo programático para saber si ejecutar algo o no
* Para esto se utiliza el SessionContext
* Los métodos que nos sirven son getCallerPrincipal() y isCallerInRole()
* getCallerPrincipal : Nos trae el usuario principal que esta ejecutando el método
* isCallerInRole: le podemos preguntar al SessionContext cual es el rol que se esta propagando

```java
...
Principal principal = context.getCallerPrincipal():

System.out.println("principal.getName(): "+principal.getName());
System.out.println(context.isCalerInRole("bronce"));

...
```
