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



###Arquitectura

El contenedor web funge como la puerta al contenedor EJB, esta puerta realiza la autenticación y propaga el sujeto autenticado a contenedor EJB. El contenedor EJB a continuación realiza la autorización previa para permitir que la invocación EJB pase (Autorizacion).

Cuando se accede al contenedor EJB por un cliente no web, el contenedor EJB sí realiza la autenticación y autorización de las credenciales recogidos y proporcionados por el CAC. Contenedores Web y EJB albergan diferentes conjuntos de recursos y por lo tanto cada uno de ellos tiene su mecanismo de autorización por separado adecuado para sus componentes desplegados

![](http://snag.gy/bTU15.jpg)

###EJB MODULE SECURITY

Tal como coen los contenedores web y podemos reforzar la seguridad en los módulos EJB también.

En un módulo EJB podemos reforzar la seguridad (autenticación y autorización) en Entities Beans y Session beans. 

En la imagen anterior se puede ver que o bien acceder a los EJB a través de contenedores Web o por medio del *Application Conteiner Client(ACC)*. 

En el primer método, el contenedor Web lleva a cabo la autenticación y propagar el llado al objeto de contenedor EJB. En el segundo método, el ACC realiza la autenticación y pasar sobre el durante la inicialización del contexto al contenedor EJB de autorización

Cada aplicación Java EE pueden consistir de múltiples módulos como se muestra  Cada uno de estos módulos puede tener cero o más descriptores de despliegue que puede contener diferente tipos de configuración para los componentes de la aplicación (JSP, Servlets, EJB, Etc.) incluyendo pero no limitado a sus descripciones de seguridad.

![Security.pdf Dzone](http://snag.gy/uerIP.jpg)

Se muestra estos archivos y su ubicación. Aunque todos el vendedor implementación específica descriptores están en formato XML que no es un requisito.

![Security.pdf Dzone](http://snag.gy/575iR.jpg)


Imaginemos que tenemos el siguiente *entity bean*

```java
@Entity 
public class Employee implements Serializable { 
    public String getName() { 
        return “name”; 
    } 
    public void promote(Position toPosition) { 
          //promote the emplyee 
    } 
    public List<EvaluationRecords> getEvaluationRecords() { 
       List<EvaluationRecords> evalRecord; 
       //return a list containing all 
       // EvaluationRecords of 
      //this employee 
      return evalRecord; 
    } 
    public List<EvaluationRecords> getEvaluationRecords(Date from, Date to) 
{ 
List<EvaluationRecords> evalRecord; 
//return a list containin all 
//productivity evaluation of 
//this employee in the given time range 
return evalRecord; 
} 
@Id 
private Integer id; 
public Employee() { 
} 
}
```
Ahora en el descriptor de despliegue estándar tenemos puede tener algo como el siguiente fragmento de restrinja la ejecución del un(os) método(s) del bean Empleado sobre ciertos roles:

```xml
<method-permission> 
   <role-name>manager</role-name> 
   <method> 
     <ejb-name>Employee</ejb-name> 
     <method-name>getName</method-name> 
   </method> 
</method-permission> 

<method-permission> 
    <role-name>manager</role-name> 
    <method> 
      <ejb-name>employee</ejb-name> 
      <method-name>getEvaluationRecords</method-name> 
      <method-params> 
      <method-param>from</method-param> 
      <method-param>to</method-param> 
      </method-params> 
    </method> 
</method-permission>
<method-permission> 
    <role-name>hr_manager</role-name> 
   <method> 
      <ejb-name>Employee</ejb-name> 
      <method-name>*</method-name> 
   </method> 
</method-permission> 
```

Este fragmento se debe colocar dentro de la declaración de EJB para invocar cualquier método del EJB bajo el rol dado.

El fragmento está instruyendo al contenedor EJB para permitir que cualquier sujeto con rol manager que invoque el metodo getName, y sólo los getEvaluationRecords sobrecargas que toma un intervalo de fechas. Entonces se permite que cualquier sujeto con rol hr_manager invocaque todos los métodos del ejb Employee

Como web.xml tendremos que incluir definiciones de roles en el descriptor de despliegue . Así que tendremos que añadir tres elementos de seguridad en funciones en el ejb-jar.xml para definir los roles que estamos utilizando. La sintaxis es la mismo que el elemento web.xml

Dijimos que el módulo EJB realiza la autenticación sólo cuando se accede desde el ACC y todas las configuraciones de la autenticación son proporcionadas por los descriptores de despliegue específicos del proveedor.

Vendedor descriptor de despliegue específico para el módulo EJB están a continuacion:

![](http://snag.gy/nCYqt.jpg)

###Security Annotation of EJB modules in Java EE 6

Java EE ofrece un rico conjunto de anotaciones relacionadas con la seguridad para los módulos EJB. Cada una de estas anotaciones se puede aplicar sobre uno o más tipos.


El siguiente fragmento muestra cómo podemos usar estas anotaciones a aplicar las mismas restricciones de seguridad que declaramos en el descriptor de despliegue se muestra en la lista 4 en el código fuente de la entidad que se muestran en el Listado 3



* Hay muchas capas de seguridad que se pueden implementar en una aplicación JEE
* Para entender como se maneja la seguridad en EJB 3.1 debemos tener contexto de la seguridad en todas las capas de JEE 



Como contenedor web y el módulo Web podemos reforzar la seguridad de EJB módulos.
En un módulo EJB podemos reforzar la seguridad (autenticación y Autorización) en Beans de Entidad y beans de sesión. Sin seguridad cumplimiento de los bancos multilaterales de desarrollo.

En la imagen anterior se puede ver que, o bien acceder a los EJB a través de Web contenedor o la ACC. En el primer método, las conductas de contenedores Web la autenticación y propagar el objeto de contenedor EJB cuando utilizando EJB. En el segundo método, el ACC realiza la autenticación y pasar sobre el tema durante la inicialización del contexto a la EJB recipiente para la autorización.

###Descriptores de despliegue del módulo EJB

Cada módulo EJB tiene uno o más despliegue descripción que contiene elementos de despliegue del módulo EJB estándar y proveedor Información específica.

Durante esta sección asumimos que tenemos un bean de entidad nombrada Empleado como sigue:

```java
@Entity 
public class Employee implements Serializable { 
   public String getName() { 
      return “name”; 
   } 
   public void promote(Position toPosition) { 
      //promote the emplyee 
   } 
   public List<EvaluationRecords> getEvaluationRecords() { 
      List<EvaluationRecords> evalRecord; 
      //return a list containing all EvaluationRecords of this employee 
      return evalRecord; 
   } 
   public List<EvaluationRecords> getEvaluationRecords(Date from, Date to){ 
      List<EvaluationRecords> evalRecord; 
      //return a list containin all 
      //productivity evaluation of this employee in the given time range 
      return evalRecord; 
   } 
   @Id 
   private Integer id; 
   public Employee() { 
   } 
}
```

Ahora en el descriptor de despliegue estándar tenemos puede tener algo así como el siguiente fragmento de restringir la ejecución de la Empleado métodos de frijol a ciertos roles

```xml
<method-permission> 
<role-name>manager</role-name> 
<method> 
<ejb-name>Employee</ejb-name> 
<method-name>getName</method-name> 
</method> 
</method-permission> 
<method-permission> 
<role-name>manager</role-name> 
<method> 
<ejb-name>employee</ejb-name> 
<method-name>getEvaluationRecords</method-name> 
<method-params> 
<method-param>from</method-param> 
<method-param>to</method-param> 
</method-params> 
</method> 
</method-permission>
<method-permission> 
<role-name>hr_manager</role-name> 
<method> 
<ejb-name>Employee</ejb-name> 
<method-name>*</method-name> 
</method> 
</method-permission> 
```

Este fragmento se debe colocar dentro de la declaración de EJB para invocar cualquiermétodo del EJB bajo  el rol dado.

El fragmento está instruyendo contenedor EJB para permitir cualquier tema con rol de administrador para invocar el método getName, y sólo el Registros de Evaluación netos sobrecargas que tiene un rango de fechas. Entonces eso permite a cualquier tema con hr_managerrole invocar todos los métodos del EJB Empleado.

Como en el web.xml tendremos que incluir definiciones de roles en el despliegue descriptor. Así que tendremos que añadir tres elementos *<security-role>* en el archivo ejb-jar.xml para definir los roles que estamos utilizando. La sintaxis es la mismo que en el web.xml que se describio antes.

Dijimos que el módulo EJB realiza la autenticación sólo cuando se accede desde el CAC(App java SE) y todas las configuraciones de la autenticación es proporcionada por los descriptores de despliegue específicos del proveedor

Los descriptores de despliegue específicos del proveedor para el módulo EJB están a continuacion

GlassFish (sun-ejb-jar.xml)

(1) Definir el mapeo del rol utilizando la misma sintaxis que en el archivo sun-web.xml
(2) agregar transporte de la seguridad del en los EJB utilizando el subelemento *ior-security-config* del elemento ejb.
(3) agregar ademas de Servicios Web declaraciones de seguridad que utilizan el *endpoint* del servicio  web subelemento del elemento ejb.
(4) Especificación del reino de autenticación para los EJB cuando se accede a ellos por el ACC usando:

###Anotación de Seguridad de módulos EJB en Java EE 6

Java EE ofrece un rico conjunto de anotaciones relacionadas con la seguridad para el EJB módulos. Cada una de estas anotaciones se pueden aplicar en una o más tipos, como se explica anteriormente 

El siguiente fragmento muestra cómo podemos usar estas anotaciones para aplicar las mismas restricciones de seguridad que declararon en el descriptor de despliegue se muestra en la lista 4 en el código fuente se muestra en la entidad

```java
@Entity 
@DeclareRoles({“manager”,”hr_manager”})
public class Employee implements Serializable { 
@RolesAllowed({“manager”,”hr_manager”})
public String getName() { 
return “name”; 
} 
@RolesAllowed(”hr_manager”)
public void promote(Position toPosition) { 
//promote the emplyee 
} 
@RolesAllowed({“manager”,”hr_manager”})
public List<EvaluationRecords> getEvaluationRecords() { 
List<EvaluationRecords> evalRecord; 
//return a list containing all 
// EvaluationRecords of 
//this employee 
return evalRecord; 
} 
@RolesAllowed(”hr_manager”)
public List<EvaluationRecords> getEvaluationRecords(Date from, Date to) { 
List<EvaluationRecords> evalRecord; 
//return a list containin all 
//productivity evaluation of 
//this employee in the given time range 
return evalRecord; 
} 
@Id 
private Integer id; 
public Employee() { 
} 
}
```

Usando sólo dos anotaciones @RolesAllowed y @DeclareRoles, nos libera de la adición de todos los elementos del descriptor de despliegue.

Similar al módulo web que tenía una carrera como elemento de la norma descriptor de despliegue, aquí en el módulo EJB tenemos el mismo elemento. Este elemento permitirá llamadas salientes desde el EJB de utilizar una función específica incluido en el elemento *role-name*

```xml
<security-identity>
<run-as>
<description/>
<role-name>internal_role</role-name>
</run-as>
</security-identity>
```

Este fragmento de código debe ser colocado en el interior del elemento de la declaración de EJB el descriptor de despliegue

####Asegurar Módulos EJB mediante programación 

Podemos usar el contexto EJB, javax.ejb.EJBContext, para comprobar
si el usuario actual tiene un rol específico utilizando el método isCallerInRole  o podemos extraer el nombre principal del sujeto utilizando el método getCallerPrincipal. 

Por ejemplo:

```java
@Stateless 
public class EmployeeServiceBean 
{ 
@Resource 
SessionContext ctx; 
public void raiseEmployeePaygrade(int amount, long empID){ 
Employee employee = null; 
//find the employee 
String raisedBy =ctx.getCallerPrincipal().getName(); 
employee.raisePayGrade(850000, raisedBy); 
//persist the employee 
} 
}
```

En el código del ejemplo anterior inyectamos el contexto y luego utilizamos para obtener el nombre principal. Entonces lo usamos para mantener registro de quién cambiado el salario de los empleados.

Podemos utilizar el interceptor *around Invoke* para interceptar un métodos negocio EJB . Interceptar la llamada nos permite acceder al nombre del método, sus parámetros, el contexto EJB (y por lo tanto a los  métodos isCallerInRole y getCallerPrincipal). Podemos realizar tareas como la seguridad comprobar, chequeo y la auditoría o para cambiar los valores de los parámetros de métodos usando interceptores.

```java
public class SampleInterceptor { 
@Resource 
private EJBContext context; 
@AroundInvoke 
protected Object audit(InvocationContext ctx) throws Exception { 
Principal p = context.getCallerPrincipal(); 
if (userIsValid(p)) { 
//do some logging... 
}else{ 
//logging and raising exception.. 
} 
return ctx.proceed(); 
} 
}
```

Para utilizar este interceptor sólo tenemos que colocar una anotación a un EJB, por ejemplo para interceptar cualquier llamada al método de *EmployeeServiceBean* podemos hacer lo siguiente.

```
@Interceptors(SampleInterceptor.class)
@Stateless 
public class EmployeeServiceBean {
     // Source code omitted.
}
```

Los Interceptors puede esar a nivel clases, métodos o ambos. Para excluir un método desde un interceptor de nivel de clase podemos utilizar la anotacion @ExcludeClassInterceptors para ese método.

Podemos utilizar el elemento interceptor de ejb-jar.xml descriptor de despliegue para especificar interceptores si se prefiere.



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