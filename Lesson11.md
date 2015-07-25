##Seguridad en JEE 6

En la EE 6 los conceptos de seguridad son los siguientes

* Transporte de Protección de Datos
  - Se garantiza la confidencialidad e integridad de la información que se transporta a través de la red.
  - Sistemas utilizan una combinación de intercambio de certificados y cifrado para lograr esta seguridad.

* Identificación de llamada y autenticación
  - Es el proceso de verificación de la identidad de los usuarios y asegurándose de que son quienes dicen que son.
  - La mayoría de los sistemas utilizan desafíos de contraseñas, certificados de cliente, o digiere para realizar esta tarea.

* Acceso Implementación de Control de Recursos
  - Se determina quién puede hacer qué.
  - La autorización es el proceso de asignación de permisos para usuarios autenticados

###Arquitectura

* Hay muchas capas de seguridad que se pueden implementar en una aplicación JEE
* Para entender como se maneja la seguridad en EJB 3.1 debemos tener contexto de la seguridad en todas las capas de JEE 

![](http://snag.gy/bTU15.jpg)

![](http://snag.gy/XvpYf.jpg)

###JSE/JEE-   Security

* JAAS: Es el estándar que proporciona java para el manejo de seguridad en JSE, aunque es estándar su  implementación es difícil y engorrosa.
* Con JAAS puedes restringir el acceso a crear archivos, sockets, apis.. Etc
* JACC: Es el estándar para la seguridad en aplicaciones JEE, donde podemos encontrar los permisos por roles 
que utilizan los EJB desde la versión JEE 1.3 

El esquema general en las capas de JEE 6 

![](http://snag.gy/yjTAv.jpg)

* Hay de 2 tipos: declarativa y programática
* La seguridad en la capa de EJB no autentica solo autoriza
* Se pueden utilizar anotaciones o el descriptor de despliegue
* Se usan «Roles» para poder decir «QUIEN» puede llamar «QUE»
* **@DeclareRoles** , **@RolesAllowed**, **@RunAs**, **@PermitAll**, **@DenyAll**.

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


![](http://snag.gy/q6FGl.jpg)
![](http://snag.gy/BTIoN.jpg)
![](http://snag.gy/kG1Y0.jpg)
![](http://snag.gy/c0t3d.jpg)
![](http://snag.gy/Do0aQ.jpg)
![](http://snag.gy/4o1cP.jpg)
![](http://snag.gy/nRkHf.jpg)

![](http://snag.gy/mBAYc.jpg)
![](http://snag.gy/b1j5f.jpg)
![](http://snag.gy/W9hKJ.jpg)
![](http://snag.gy/aVuRS.jpg)