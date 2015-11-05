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

###JSE/JEE-   Security

* JAAS: Es el estándar que proporciona java para el manejo de seguridad en JSE, aunque es estándar su  implementación es difícil y engorrosa.
* Con JAAS puedes restringir el acceso a crear archivos, sockets, apis.. Etc
* JACC: Es el estándar para la seguridad en aplicaciones JEE, donde podemos encontrar los permisos por roles 
que utilizan los EJB desde la versión JEE 1.3 


###Arquitectura

El contenedor web funge como la puerta al contenedor EJB, esta puerta realiza la autenticación y propaga el sujeto autenticado a contenedor EJB. El contenedor EJB a continuación realiza la autorización previa para permitir que la invocación EJB pase (Autorizacion).

Cuando se accede al contenedor EJB por un cliente no web, el contenedor EJB sí realiza la autenticación y autorización de las credenciales recogidos y proporcionados por el *Application Conteiner Client(ACC)*. 

Contenedores Web y EJB albergan diferentes conjuntos de recursos y por lo tanto cada uno de ellos tiene su mecanismo de autorización por separado adecuado para sus componentes desplegados

![](http://snag.gy/bTU15.jpg)

###EJB MODULE SECURITY

Tal como con los contenedores web también podemos reforzar la seguridad en los módulos EJBs,

En un módulo EJB podemos reforzar la seguridad (autenticación y autorización) en Entities Beans y Session beans. 

En la imagen anterior se puede ver que o bien acceder a los EJB a través de contenedores Web o por medio del ACC. 

En el primer método, el contenedor Web lleva a cabo la autenticación y propagar el llamado al objeto de contenedor EJB. En el segundo método, el ACC realiza la autenticación del sujeto y pasa durante la inicialización del contexto la autorización al contenedor EJB 

Cada aplicación Java EE pueden consistir de múltiples módulos como se muestra  Cada uno de estos módulos puede tener cero o más descriptores de despliegue que puede contener diferente tipos de configuración para los componentes de la aplicación (JSP, Servlets, EJB, Etc.) incluyendo pero no limitado a sus descripciones de seguridad.

![Security.pdf Dzone](http://snag.gy/uerIP.jpg)

###Ejemplo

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

Ahora en el descriptor de despliegue puede tener algo como el siguiente fragmento que restrinja la ejecución de método(s) del EntityBean Employee sobre ciertos roles:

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

Este fragmento se debe colocar dentro de la declaración de EJB (ejb-jar.xml) para invocar cualquier método del EJB bajo los roles dados.

El fragmento está instruyendo al contenedor EJB para permitir que cualquier sujeto con rol manager pueda invocar el metodo getName y sólo la sobrecarga de método getEvaluationRecords que toma un intervalo de fechas. 

y finalmente se permite que cualquier sujeto con rol hr_manager invocaque **todos** los métodos del ejb Employee

Finalmente tenemos (Como en el web.xml) que incluir las definiciones de roles en el descriptor de despliegue, así que tendremos que añadir 2 elementos *\<security-role\>* en el archivo ejb-jar.xml para definir los roles que estamos utilizando. La sintaxis es la mismo que en el web.xml es decir:

```xml
<!--Estos roles deberan ir en nuestro ejb-jar.xml-->
<security-role> 
<description>All Manager </description> 
<role-name>manager</role-name> 
</security-role>
```

Dijimos que el módulo EJB realiza la autenticación sólo cuando se accede desde el ACC y todas las configuraciones de la autenticación son proporcionadas por los descriptores de despliegue específicos del proveedor. 

Aqui estan algunos DD de Vendedors específicos para el módulo EJB a continuacion:

![](http://snag.gy/nCYqt.jpg)

Entonces Si no se ocupa un modulo web se definen en el archivo de Despliegue del modulo ejb, dentro de la carpeta META-INF el archivo ***sun-ejb-jar.xml*** para nuestro GlassFish, con el resto de los siguientes pasos:

(1) Definir el mapeo del rol utilizando la misma sintaxis que en el archivo sun-web.xml

(2) Agregar seguridad al transporte en los EJB utilizando el subelemento *ior-security-config* del elemento ejb.

(3) Agregar declaración de seguridad de webservices utilizando el subelemento *webservices-endpoint*  del elemento ejb.

(4) Especificación del reino de autenticación para los EJB cuando se accede a ellos por el ACC usando:

```xml
<ior-security-context>
  <as-context>
     <realm>myrealm</realm> 
  </as-context>
</ior-security-context>
```
En caso de si tener un modulo web en la aplicacion vamos a tener las siguientes consideraciones en GlassFish

* Mapear los roles en glassfish-web.xml y no en el sun-ejb-jar.xml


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

Si necesitamos mapear los roles de nuestra aplicación en el servidor esto significaría que por medio de la consola de administración del application server dicho mapeo crearía los roles a nivel global y todo los ear's, war's deployados en él tendrían acceso a los mismos roles.

![](http://snag.gy/qPpPM.jpg)

##Security Annotation of EJB modules in Java EE

Java EE ofrece un rico conjunto de anotaciones relacionadas con la seguridad para los módulos EJB. Cada una de estas anotaciones se puede aplicar sobre uno o más tipos.

Consideraciones:

* Se usan «Roles» para poder decir «QUIEN» puede llamar «QUE»
 + **@DeclareRoles** 
 + **@RolesAllowed**
 + **@RunAs**
 + **@PermitAll**
 + **@DenyAll**.
* Para poder iniciar los llamados a métodos por roles se necesita de un cliente que se autentique y propague los roles de seguridad y esta parte le compete por completo a JEE y no a la capa de EJB
![](http://snag.gy/ADt8x.jpg)
* Esta seguridad esta basada en JNDI con credenciales o un cliente web (servlet,ejbs, jsfs. etc) con los roles mapeados y credenciales Por lo que configurar un cliente ya se mensiono, depende totalmente del proveedor de servidor de aplicaciones


![](http://snag.gy/WKYSA.jpg)

###@DeclareRoles 

* Declara los roles permitidos en la aplicación (Solo se puede usar a nivel de clase)

```java
@Stateless
@DeclareRoles({"A","B","C"})
public class EjemploSessionBean
```

###@RolesAllowed

* Define y declara los roles que pueden utilizarse para ejecutar un método(Se puede utilizar a nivel de clase o método)
* RolesAllowed y DeclareRoles  pueden convivir
* «Deployment Descriptor» sobreescribe a @RolesAllowed 

A nivel de clase:

```java
@RolesAllowed({"A","B","C"})
public class EjemploSessionBean{
...
}

A nivel de método:

...java
@RolesAllowed({"A","B"})
public String saludoEjb() throw new UnsupportedOperation{
}
```

###@RunAs

¿Se pueden llamar a un EJB con roles desde otro EJB sin pasar por autenticación?

![](http://snag.gy/R5g3j.jpg)

* La anotación @RunAs nos permite inicializar la propagación de los «roles» con un «rol» especifico

###@PermitAll & @DenyAll

* @PermitAll se puede usar a nivel de clase o método, permite que el método o ejb pueda ser accesado por  cualquier rol, @PermitAll > @RolesAllowed 
* @DenyAll, no se pude acceder por ningún rol a los métodos marcador por esta anotación
* Un método normal de ejb sin seguridad se dice que es un «uncheked method» que se comporta como un @PermitAll 

En resumen, las anotaciones puede aplicarse de la siguiente forma

![](http://snag.gy/jHBl5.jpg)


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

El siguiente fragmento muestra cómo podemos usar estas anotaciones para aplicar las mismas restricciones de seguridad que declararon en el descriptor de despliegue se muestra [el el Ejemplo](Lesson11#ejemplo) del código fuente se muestra en la entityBean Employee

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

Usando sólo dos anotaciones @RolesAllowed y @DeclareRoles, nos libera de la agregar todos los elementos al descriptor de despliegue.

Así como se tenia en el módulo web un *run-as* en el descriptor de despliegue, aquí en el módulo EJB tenemos el mismo elemento. Este elemento permitirá llamadas salientes desde el EJB para utilizar un rol específico incluido en el elemento *role-name*


```xml
<security-identity>
   <run-as>
       <description/>
       <role-name>internal_role</role-name>
   </run-as>
</security-identity>
```

Este fragmento de código debe ser colocado en el interior del elemento de la declaración de EJB el descriptor de despliegue


####Seguridad de Módulos EJB programaticamente

Podemos usar el javax.ejb.EJBContext para comprobar si el usuario actual tiene un rol específico utilizando el método isCallerInRole  o podemos extraer el nombre principal del sujeto utilizando el método getCallerPrincipal. 

Por ejemplo:

```java
@Stateless 
public class EmployeeServiceBean{ 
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

En el código del ejemplo anterior inyectamos el contexto y luego lo utilizamos para obtener el nombre principal. Entonces lo usamos para mantener registro de quién cambiado el salario de los empleados.

Podemos utilizar el interceptor *around Invoke* para interceptar un métodos negocio EJB . Interceptar la llamada nos permite acceder al nombre del método, sus parámetros, al contexto EJB (y por lo tanto a los  métodos isCallerInRole y getCallerPrincipal). Podemos realizar tareas como la comprobacion de seguridad , chequeo y la auditoría o para cambiar los valores de los parámetros de métodos usando interceptores.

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

```java
@Interceptors(SampleInterceptor.class)
@Stateless 
public class EmployeeServiceBean {
     // Source code omitted.
}
```

Los Interceptors se puede usar a nivel clase, métodos o ambos. Para excluir un método desde un interceptor de nivel de clase podemos utilizar la anotacion @ExcludeClassInterceptors para ese método.

Podemos utilizar el elemento interceptor de ejb-jar.xml descriptor de despliegue para especificar interceptores si se prefiere.