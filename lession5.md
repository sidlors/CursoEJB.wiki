
##Nuestro progreso

![](http://snag.gy/jfV8j.jpg)

______________________________________________________________
##Tipos de Contenedores

Un contenedor EJB puede ser implementado de alguna de las siguientes formas:

* EJB Full Implementation: Una  implementacion completa de Java EE
* EJB Lite: Una versión recortada para dar soporte a [Java EE profiles]()
* Embeddable: Mínimo, pero útil para hacer pruebas unitarias([ejemplo]())

______________________________________________________________
##Identidad

Un cliente EJB de alguna interface del bean puede  determinar si dos interfaces hacen referencia al mismo objeto de sesion usando el metodo equals.

###Stateless Identity

```java
@EJB Cart cart1;
@EJB Cart cart2;
...
if (cart1.equals(cart1)) { // this test must return true
...
}
...
if (cart1.equals(cart2)) { // this test must also return true
...
}
```
###Conclusión

*Todos los objetos de negocio referencian la misma All business object references of the same interface type for the same stateless session bean have the same object identity...*


###Stateful Identity

```java
@EJB Cart cart1;
@EJB Cart cart2;
...
if (cart1.equals(cart1)) { // this test must return true
...
}
...
if (cart1.equals(cart2)) { // this test must return false
...
}
```

###Conclusión

*Stateful session bean references ... to different session bean instances will not have the same identity.*

______________________________________________________________
###Ciclo de vida del un EJB

Todo Session EJB tiene los siguientes estados durante la vida de la aplicación en el contenedor

* Does not exist: Un SB esta en estado de no existenia despues de que haya sido _deployado_ en el EJB Container pero antes de que una instania del EJB y el session bean haya sido creado.

* Instantiation: Even though a session bean is a server-side extension of the client, the client is not directly responsible for instantiating the bean. After loading the bean’s class, the container invokes newInstanceon the class to perform the instantiation.
* @PostConstruct callback: When a session bean transitions from the “instantiation” state to the “ready” state, it transitions through the @PostConstructphase. The @PostConstructlifecycle callback is invoked after the container performs its container-specific initialization of the bean and before the container executes any 
business methods. 
* Ready: A session bean transitions to the “ready” state after the @PostConstruct callback is executed and no exceptions occur. When a session bean is in the ready state, it can perform methods on behalf of the client, including participating in transactions.
* @PreDestroycallback: When a stateless session bean transitions from the “ready” state to the “does not exist” state, its @PreDestroylifecycle callback is invoked

###Ciclo de Vida de un EJB Stateless

EJB- Ciclo de vida de un Stateless

* El contenedor recibe una petición al bean y decide crearlo, inyecta dependencias (otro EJB) y manda a llamar a __@PostConstruct__

* En ready se pueden mandar a llamar los métodos del bean

* Cuando el contenedor decide remover el bean se llama a __@PreDestroy__

![](http://snag.gy/mp48e.jpg)

###Ciclo de Vida de un EJB Stateful

* El contenedor decide si lo remueve o lo crea dependiendo del pool de beans

* PostConstruct
* En el estado ready se pueden mandan a llamar los métodos del bean
* PrePassivate
* PostActivate
* __@Remove__ solo existe con Stateful y se manda a llamar antes que  __@PreDestroy__
* PreDestroy

**El metodo anotado con @Remove, debe ser publico, si se llama dos veces al mismo método se tendría la excepción javax.ejb.NoSuchEJBException**
**The method with @Remove is the only lifecycle event handler method that is under the control of the client**

![](http://snag.gy/GH3wT.jpg)

###_CallBacks_

_Callback_ es el mecanismo con el que cuenta el container para interceptar el ciclo de vida de los EJB's y asi informar, si se desea, al cliente acerca de los momentos en el ciclo de vida del ejb. La especificación EJB 3.1  nos provee de anotaciones para manejar los métodos que tienen esta tarea. el contenedor EJB Container  llama a estros métodos que podemos definir dentro del ejb mismo o si se prefiere en una clase separada

###Reglas Para definir Callbacks

La estructura para definir un callback es a siguiente

  > @Annotation anyAccessModifier void methodName()

*Callback methods can throw runtime exceptions*
*Callback methods must not throw application exceptions*
_________________________________________________________
###Invocaciones asíncronas a un EJB

Las invocaciones asíncronas de métodos de un Session Bean es una de las características más interesantes de esta nueva versión. Puede utilizarse en todos los tipos de beans, en todas las vistas. Las especificación define que una invocación asíncronas tiene que retornar al cliente antes de que el contenedor entregue la invocación a la instancia del bean. Esto eleva la utilización de los Session Bean a un nuevo nivel, permitiendo que los desarrolladores se beneficien de invocaciones asíncronas a los beans, lanzando así flujos de procesos en paralelo.

Un método se marca como asincrónico usando la anotación Asynchronous, **la cual puede aplicarse a un método o a una clase**. 

>Asynchronous methods are typically used for long-running operations, for processor-intensive 
tasks, for background tasks, to increase application throughput, or to improve application 
response time if the method invocation result is not required immediately

Es posible que la invocación del mismo método puede comportarse diferente dependiendo de la interfaz que se utilice

**El tipo de retorno de un método asincrónico debe ser void o Future\<V\>, siendo V el tipo del valor del resultado.**

**Si se usa void, entonces el método no puede declarar excepciones.**

En el caso de que el método en cuestión regrese algún objeto

As part EJB 3.1, a utility class known as AsyncResult can be used to represent a Future.
* The javax.ejb.AsyncResult<V> class is a concrete implementation of the 
Future<V>interface provided as a helper class for returning asynchronous results


###Future Interface

El uso del tipo de retorno Future sólo tiene que ser visible desde el punto de vista del cliente. Entonces, si el método m sólo está definido como asincrónico en la interfaz, entonces sólo la declaración del método en la interfaz debe devolver Future, y la declaración en la clase del bean (o en cualquier interfaz de negocio) puede ser definida como tipo de retorno V.

La interfaz Future se agregó a Java 5 y brinda cuatro métodos:

* cancel(boolean mayInterruptIfRunning) - intenta cancelar la ejecución del método asincrónico. El contenedor intentará cancelar la invocación si todavía no fue iniciada. Si la cancelación resulta exitosa el método devuelve true, sino false. 
El parámetro mayInterruptIfRunning controla, en caso de que no pueda detenerse la invocación, si el bean destino tiene visibilidad del pedido de cancelación del cliente.

* get() - retorna el resultado del método cuando termina. Este método tiene dos versiones sobrecargadas, una que se bloquea hasta que termine la ejecución, y la otra que recibe un timeout como parámetro.

* isCancelled() - indica si el método fue cancelado.

* isDone() - indica si el método terminó exitosamente.

La especificación indica que el contenedor debe proveer la clase AsyncResult, que consiste en una implementación de la interfaz Future que toma el valor de resultado como parámetro del constructor.

 ```java
@Asynchronous
public Future<String> sayBye() {
    String bye = executeLongQuery();
    return new AsyncResult<String>(bye);
}
 ```
 


  ```java
@Stateless
public class ByeEJB implements ByeLocal, ByeRemote { 
 
    public String sayBye() { (...) }
 
}
  ```

 ```java
@Local
@Asynchronous
public interface sayBye { 
    public Future<String> flushBye();
} 
 ``` 

 ```java
@Remote
public interface ByeRemote { 
    public String sayBye();
} 
```

La interfaz SessionContext está mejorada para incluir al método wasCancelCalled, el cual retorna true si el cliente invoca al método Future.cancel con el parámetro mayInterruptIfRunning en true.

 ```java
@Resource
SessionContext ctx;
 
@Asynchronous
public Future<String> sayBye() {
    String bye = executeFirstLongQuery();
    if (!ctx.wasCancelCalled()){
        bye += executeSecondLongQuery();
    }
    return new AsyncResult<String>(bye);
}
```

Nótese que el método get de la interfaz Future declara una ExceutionException. Si el método asincrónico lanza una excepción de aplicación, entonces esta excepción se propagará al cliente a través de una ExecutionException. La excepción original estará disponible usando el método getCause.

 ```java
@Stateless
public class ByeEJB implements ByeLocal { 
 
    public String sayBye() throws MyException { 
        throw new MyException();
    }
 
}
```

```java
@Local
@Asynchronous
public interface ByeLocal { 
    public Future<String> sayBye();
} 
```

Del Lado del cliente

 ```java
//Client
@Stateless
public class ClientEJB { 
 
    @EJB
    ByeLocal byeEjb;
 
    public void invokeSayBye() { 
        try {
            Future<String> futStr = byeEjb.sayBye();
        } catch(ExecutionException ee) {
            String originalMsg = ee.getCause().getMessage();
            System.out.println("Mensaje original del error:" + originalMsg);
        }
    }
 
}
``` 
**El contexto de la transacción del cliente no se propaga a la ejecución del método asincrónico**. Por lo tanto podemos concluir que:

* Si el método m se define con transacción REQUIRED, entonces va a funcionar como REQUIRES_NEW.
* Si el método m se define con transacción MANDATORY, entonces siempre se lanzará una TransactionRequiredException.
* Si el método m se define con transacción SUPPORTS, entonces nunca va a ejecutarse en un contexto transaccional.
En cuanto a la propagación de seguridad, la misma funciona igual que con métodos sincrónicos.


###Advanced Session Bean Configuration

There are a number of different ways to explicitly provide configuration information:
* Specify values for @Stateless, @Stateful or @Singletonannotation name-value pairs

###Resumen del Capitulo

1. EJB components run in an EJB container.
2. The identity equality of session beans can be determined through the equals method.
3. Session beans can receive notification of lifecycle transitions through lifecycle callbacks.
4. A session facade can be created using JNDI or dependency injection.
5. Session beans support asynchronous processing through the @Asynchronous annotation.
6. Fine-grained control of an EJB can be performed using attributes or a deployment descriptor