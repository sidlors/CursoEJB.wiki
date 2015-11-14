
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

* Instantiation: A pesar de que un SB es una extensión del lado del servidor para el cliente, el cliente no es directamente responsable de crear instancias. Después de cargar la clase del bean, el contenedor hace el new de la Instancia de la clase para llevar a cabo la creación de instancias.

* @PostConstruct callback: Cuando un bean va la transiccion del estado _"Instantiation"_ a _"Ready"_, la llamada al método anotado con PostConstructphase es invocado por el contenedor. la llamada @PostConstruct se invoca después de que el contenedor realiza su inicialización del bean (*especifica de cada contenedor*) y antes de que el bean ejecute cualquiera de sus métodos de negocio.

* Ready: La transiciones de un SB esta en estado "listo" después de la devolución del callBack @PostConstruct siempre que se ejecuta y **no se produzca excepciones**. Cuando un bean de sesión está en el estado listo, se puede realizar métodos del lado del cliente, incluyendo la participación en las transacciones.

* @PreDestroy callback: Cuando un SB trasciende del estado _"Ready"_ a “does not exist” state su Metodo @PreDestroy  es invocado.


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

**El método anotado con @Remove es el único método controlador de eventos del ciclo de vida que está bajo el control del cliente**

![](http://snag.gy/GH3wT.jpg)


###Reglas Para definir Callbacks

La estructura para definir un callback es a siguiente

  > @Annotation cualquierModificadorAcceso void nombreMetodo()

*Los métodos Callback pueden lanzar runtime exceptions*
*Los métodos Callback no deben lanzar application exceptions*
_________________________________________________________
###Invocaciones asíncronas a un EJB

Las invocaciones asíncronas de métodos de un Session Bean es una de las características más interesantes de esta nueva versión. Puede utilizarse en todos los tipos de beans, en todas las vistas. Las especificación define que una invocación asíncronas tiene que retornar al cliente antes de que el contenedor entregue la invocación a la instancia del bean. Esto eleva la utilización de los Session Bean a un nuevo nivel, permitiendo que los desarrolladores se beneficien de invocaciones asíncronas a los beans, lanzando así flujos de procesos en paralelo.

Un método se marca como asincrónico usando la anotación Asynchronous, **la cual puede aplicarse a un método o a una clase**. 

>Métodos asíncronos se utilizan normalmente para operaciones de larga duración, para las tareas de uso intensivo del procesador, para las tareas de _back-end_, para mejorar _performance_ de aplicaciones, o para mejorar el tiempo de respuesta de la aplicación si el resultado invocación de método no se requiere de inmediato.

Es posible que la invocación del mismo método puede comportarse diferente dependiendo de la interfaz que se utilice

**El tipo de retorno de un método asincrónico debe ser void o Future\<V\>, siendo V el tipo del valor del resultado.**

**Si se usa void, entonces el método no puede declarar excepciones.**

En el caso de que el método en cuestión regrese algún objeto

Como parte de EJB 3.1, una clase de utileria conocida como javax.ejb.AsyncResult<V> puede ser usada como la implementacion de la  interface Future<V> para regresar resultados asíncronos.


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

###Reglas y concideraciones de Llamadas Asincronas

Para habilitar la invocación asíncrona en un método que devuelve un valor, dos cosas deben hacerse:

   1. El tipo de retorno del método debe Future\<V\> en la clase del bean, así como en la interfaz.
   3. Future\<void\>  **no es** un tipo de retorno valido.
   2. Ponga anotaciónAsynchronous en la definición del método en el código de clase del bean. No hay necesidad de aplicar esta anotación en la declaración del método en la interfaz remota.

Para habilitar la invocación asíncrona en un método que devuelve void, sólo hay que poner la anotación @Asynchronous en la definición del método en el código de clase bean. Tenga en cuenta que un método de regresar vacío asíncrono **no debe lanzar ninguna excepción de aplicación**.

**El contexto de la transacción del cliente no se propaga a la ejecución del método asincrónico**. Por lo tanto podemos concluir que:

* Si el método m se define con transacción REQUIRED, entonces va a funcionar como REQUIRES_NEW.
* Si el método m se define con transacción MANDATORY, entonces siempre se lanzará una TransactionRequiredException.
* Si el método m se define con transacción SUPPORTS, entonces nunca va a ejecutarse en un contexto transaccional.
En cuanto a la propagación de seguridad, la misma funciona igual que con métodos sincrónicos.

______________________________
Considera el siguiente ejemplo:

```java
@Asynchronous     
public Future<Integer> asyncM1FutureInt() throws Exception {
         if(true) throw new MyException("XXXX");
         return new AsyncResult<Integer>(new Integer(404));
}
//(MyException extends Exception)
```
Y un cliente lo llama de la siguente forma

```java
 Future<Integer> f = beanRef.asyncM1FutureInt();   
 System.out.println(f.get());
```

**La excepcion recibida por el invocador de este metodo es java.util.concurrent.ExecutionException**

Si el método asíncrono tiene tipo de retorno Future\<V\>, una excepción encapsulada del método  es accesible para el cliente a través del método getCause() de invocación asíncrona de un método java.util.concurrent.ExecutionException lanzada desde Future.get() 

Nota que  esto es diferente de lo que ocurre para el método no-asíncrono - en cuyo caso si se lanza una excepción de aplicación, el cliente recibe la misma excepción de aplicación y si se lanza una excepción del sistema, el cliente obtiene el error EJBException.

______________________________

###Advanced Session Bean Configuration

Hay varias formas de configurar ejb de forma explicita

* Por pares de nombre-valor en @Stateless, @Stateful or @Singletonannotation

Ejemplo:

```java
@Stateful(name=”ShoppingCart”)
public class ShoppingCartBean implements ShoppingCart {
private float total;
private List productCodes;
public int someShoppingMethod(){...}
```
* Crear un archivo deployment descriptor (DD) con los componentes session  bean. ejb-jar.xml

```xml
 <ejb-jar>
 <enterprise-beans>
 <session>
 <ejb-name>ReportBean</ejb-name>
 <business-remote>services.Report</business-remote>
 <ejb-class>services.ReportBean</ejb-class>
 <session-type>Stateful</session-type>
 <transaction-type>Container</transaction-type>
 </session>
 <!-- Deployment information for additional beans goes here-->
 </enterprise-beans>

 <assembly-descriptor>
 <!-- Add assembly information here-->
 </assembly-descriptor>
 </ejb-jar>
```

* Configurar los bean usando consola administración

###Consideraciones del Capitulo
1. Los componentes EJB  se ejecutan en un contenedor EJB. (Recuerda que hay varios tipos)
2. La igualdad identidad de beans de sesión puede ser determinado a través del método de __equals__.
3. Los beans de sesión pueden recibir notificación de las transiciones del ciclo de vida a través de callbacks asociadas a su ciclo de vida.
4. Los beans de sesión apoyan el procesamiento asincrónico través de la anotaciónAsynchronous.
5. Control fino de un EJB se puede realizar utilizando atributos o un descriptor de despliegue(ejb-.xml).

* Un SFSB no podra ser passivated si esta en una transaction.
* the following should be performed in the @PostActivate method of a session bean
  + Restore transient fields using the information in non-transient fields.
  + Re-acquire resources that were released in the PrePassivate method.
