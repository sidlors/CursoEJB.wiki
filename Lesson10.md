###Ventajas de AOP: 

  - Reutilización: Por que estan por fuera del código de negocio, que puede ser utilizado a través de múltiples objetos sin implementaciones redundantes. 
  - Bajo acoplamiento: Externalizar código nos permite cambiar el comportamiento de ejecución de código aspecto sin tener que cambiar la implementación del objeto. 
  - Consistencia: AOP se puede utilizar para crear la consistencia dentro de una aplicación.

los frameworks dan soporte transversales en términos de un ciclo de vida método de invocación:

* Inicio de una invocación de método
* Fin de una invocación de método
* Procesamiento de excepción como resultado de la invocación de métodos Un interceptor:
* Método se puede definir en una misma clase de destino o en una clase interceptor asociada a la clase de destino
* Clase es distinta de la clase de objetivo.
- Sus métodos son invocados en respuesta a las invocaciones y eventos del ciclo de vida de la clase de destino

![](http://snag.gy/2gz2v.jpg)

###Receta para implementar AOP

##@AroundInvoke

* El método a ejecutar se anota con @AroundInvoke
* La clase no puede tener mas de un @AroundInvoke
* No «estatic» o «final», debe regresar Object 
* @AroundInvoke se invoca con el contexto transaccional y de seguridad

##@Interceptors

* Una vez teniendo nuestro interceptor, el EJB lo puede implementar con la anotación @Interceptors(Clase.class)
* En donde «Clase.class» es la clase con el método @AroundInvoke
* @Interceptors puede estar a nivel de clase o de método
* Una clase puede implementar mas de un interceptor @Interceptors({Inter.class,Inter2.class})
* El EJB puede implementar su propio @AroundInvoke



![](http://snag.gy/BrKQI.jpg)

* El parámetro InvocationContext, sirve para manipular los parámetros y obtener información sobre la invocación




###Reglas

Interceptores EJB
* EJB interceptores son compatibles con los beans de sesión y MDB.
* Los interceptores EJB se pueden aplicar a un EJB a nivel de método o el nivel de clase.
* Múltiples interceptores EJB se pueden aplicar para crear un escenario de encadenamiento de interceptores.
* Los  interceptores predeterminados, que se aplican a todos los componentes EJB dentro de un módulo EJB, se pueden crear a través del descriptor de despliegue
* Mediante el uso de _**@ExcludeClassInterceptor**_ y _**@ExcludeDefaultInterceptor**_ se excluyen los  interceptores de clase y por defecto, respectivamente.
* Interceptores predeterminados se pueden definir para aplicar a todos los componentes dentro de un archivo ejb-jar.xml o archivo .war


###Interceptor Life Cycle

El ciclo de vida de una instancia interceptor es el mismo que el de la instancia del bean con el que está asociado. En el caso de los interceptores asociados a los SFSB los interceptores son pasivados cuando la instancia del bean es pasivada y se activan cuando se activa la instancia del bean.

Para Stateful bean que utilizan las notificaciones sincronas de sesiones, afterBegin se produce antes de que cualquier método AroundInvoke y beforeCompletion después de todas las invocaciones AroundInvoke que terminaron.

###Exceptions in Business Method Interceptors 

Pueden los metodos Aroundinvoke de Interceptor lanzar RuntimeExcepcion y ApplicationExceptions que se son permitidos con la clausula Throws del metodo de negocio.

El método AroundInvoke pueden marcar la transacción para deshacer Rollback lanzando una excepción Runtime o llamando al método EJBContext.setRollbackOnly().


###Timer Timeout Method Interceptors

Métodos interceptores pueden ser definidos para métodos anotados con @Timeout ya sea en SBs o en MDBs. Estos se conocen como _métodos AroundTimeout_.

Dentro de un método AroundTimeout, el método InvocationContext.getTimer() devuelve el objeto javax.ejb.Timer asociado con el tiempo de espera siendo interceptada.

###Exceptions en Timer Timeout Method Interceptors

Un _métodos AroundTimeout_ puede lanzar una excepción del sistema, pero no excepciones de aplicación.

###Interceptors for LifeCycle Event Callbacks


Los metodos Lifecycle callback del interceptor son invocados sin un contexto de seguridad espeficico, se invocan en un contexto de transacción no especificado, a excepción de los metodos Métodos **PostConstruct/PreDestroy** en el SingletonBean, cuyo contexto de transacción se basa en su atributo tx asociado.

El objeto **InvocationContext** proporciona metadatos que permite métodos interceptores para controlar el comportamiento de la cadena de invocación.

###InvocationContext

* Los interceptores se ejecutan dentro InvocationContext.
* InvocationContext se pasa a un interceptor automáticamente como parte de la ejecución del interceptor.
* InvocationContext permite que el interceptor para determinar si el método de destino debe ser invocada por interrogar contexto de ejecución del método de llamada, incluyendo
su nombre, parámetros y valor de retorno



```java
public interface InvocationContext {
  public Object getTarget();
  public Method getMethod();
  public Object[] getParameters();
  public void setParameters(Object[] params);
  public Map<String, Object> getContextData();
  public Object proceed() throws Exception;
}
```

###Excepciones en Callbacks del ciclo de vida de un Bean


Los métodos interceptores pueden lanzar system runtime exceptions, pero no excepciones de aplicación. Una system runtime exceptions lanzado por cualquier método Callback del ciclo de vida interceptor hace que la instancia del bean y **sus interceptores** sean desechados después los desenrollo la cadena de interceptores.

Los metodos PreDestroycallbacks no son invocados cuando el bean y los interceptores se descartan como resultado de tales excepciones: los métodos del ciclo de vida del interceptor en la cadena deben realizar las operaciones de limpieza necesarias como las desenrolla cadena interceptor.

###Descriptor de Despliegue

El descriptor de despliegue se puede utilizar como una alternativa a las anotaciones para especificar interceptores y su unión a los beans enterprise o para anular la orden de invocación de interceptores como se especifica en las anotaciones. Ver la especificación interceptores para la definición de los elementos del descriptor de despliegue de interceptores.

Los métodos de prepasivate y postactivate se especifican mediante los elementos \<pre-pasivado\> y elementos de \<post-activate\>.

En el elemento de unión interceptor-, el elemento objetivo-nombre debe ser el nombre de una de
los beans enterprise contenidos en el ejb-jar o el valor de comodín "*".

Interceptores por default pueden ser declarados en el archivo ejb-jar.xml. Interceptores default se aplican a todos los beans enterprise en el módulo que contiene.