##Singleton EJB


###Uso

* Estado tiene que ser compartida a través de la aplicación 
* Una empresa solo grano necesita ser visitada por múltiples hilos simultáneamente 
* La aplicación necesita un bean enterprise para realizar tareas sobre inicio de la aplicación y el apagado 
* El bean implementa un servicio web


###Ciclo de vida

Todos los beans de sesión experimentan las siguientes transiciones del ciclo de vida:

• Does not exist
• Instantiation
• @PostConstructcallback
• Ready
• @PreDestroycallback


La vida de un singleton empieza cuando el contenedor realiza su instanciacion (que no es otra cosa que instanciar, inyectar dependencia y ejecutar los callsbacks de PostContruct), el comportamiento por default el contenedor es decidir cada vez que se crea un singleton, pero el desarrollador puede forzar al contenedor para inicializar el singleton bean durante el inicio de la aplicación, mediante la anotación de inicio. Por otra parte, los permisos de anotación de inicio definir dependencias en otros granos únicos. El recipiente debe inicializar todos los singleton de inicio antes de comenzar a entregar todas las solicitudes de los clientes.


El siguiente ejemplo  ofrece una visión general sobre cómo funcionan las dependencias. 


``` java
@Singleton
public class A { (...) }


@Singleton
public class B { (...) }

@Startup
public class C { (...) }


@Startup(DependsOn="B")
@Singleton
public class D { (...) }


@Startup(DependsOn=({"C", "D"})
@Singleton
public class E { (...) }

```

La instanciación de singleton A se decide por el contenedor, ya que no contiene la anotación de inicio y ningún otro singleton depende de ello. 

Singleton B se instancia durante el inicio de la aplicación y antes de singleton E D y Singleton (E depende de D, que depende de la B). 

Aunque singleton B no tiene la anotación de inicio, hay otras únicos que tienen y que dependen de ella. Singleton C se instancia durante el inicio de la aplicación, antes de Singleton E, y lo mismo ocurre singleton D. 

Finalmente, Singleton E será el último en ser instanciada durante el inicio de la aplicación.

Tenga en cuenta que el orden definido en una dependencia múltiple no se considera en tiempo de ejecución. Por ejemplo, el hecho de que E depende de C y D no significa que C será una instancia antes de D. Si ese fuera el caso, entonces D debe tener una dependencia en C. 

Un singleton puede definir una dependencia de inicio en un singleton que existe en otro módulo. El contenedor es responsable de la destrucción de todos los singletons hijos  durante el apagado de la aplicación mediante la ejecución de sus devoluciones de llamada PreDestroy. 

Las dependencias de inicio se consideran durante este proceso, es decir, si A depende de B, entonces B seguirá estando disponible siempre que A es destruido.


##Manejo de la concurrencia

Un bean singleton mantiene el estado entre invocaciones de cliente, pero este estado no sobrevive apagado o un crash de la aplicación en el contenedor.

Con el fin de hacer frente a las invocaciones de cliente simultáneas el desarrollador debe definir una estrategia de concurrencia. La especificación define dos enfoques:

###Container-managed concurrency (CMC)

El contenedor gestiona el acceso a la instancia del bean. Esta es la estrategia por defecto.

###Bean-managed concurrency (BMC)


el contenedor tiene ninguna intervención en la gestión de concurrencia, lo que permite el acceso simultáneo al bean y diferir la sincronización invocación cliente para el desarrollador. 

Con BMC es legal el uso de primitivas de sincronización como sincronizada y volátil a fin de coordinar múltiples hilos de diferentes clientes. La mayoría de las veces CMC será la elección. El contenedor maneja concurrencia usando los metadatos de bloqueo. Cada método se asocia a una lectura o un bloqueo de escritura. 

Un bloqueo de lectura indica que el método se puede acceder por muchos invocaciones concurrentes. 

Un bloqueo de escritura indica que el método sólo puede ser invocada por un cliente a la vez. Por defecto, el valor del atributo de bloqueo es de escritura. Esto se puede cambiar mediante el uso de la anotación de bloqueo, que puede ser aplicado a una clase, una interfaz de negocio, o para un método. 

Como de costumbre, el valor definido en el nivel de clase se aplica a todos los métodos pertinentes a menos que un método tiene su propia anotación. Siempre que un método de escritura con bloqueo tiene accesos concurrentes, el contenedor permite que una de ellas para ejecutarlo y mantiene los otros hasta que el método esté disponible. 

Los clientes en espera esperarán indefinidamente, a menos que se utiliza la anotación AccessTimeout, que permite definir un tiempo máximo (en milisegundos) que un cliente va a esperar, lanzando una ConcurrentAccessTimeoutException tan pronto como se alcance el tiempo de espera.

the container takes no intervention in managing concurrency, allowing concurrent access to the bean, and deferring client invocation synchronization to the developer. With BMCs it is legal to use synchronization primitives like synchronized and volatile in order to coordinate multiple threads from different clients.
Most of the times CMC will be the choice. The container manages concurrency using locking metadata. Each method is associated to a read or a write lock. A read lock indicates that the method can be accessed by many concurrent invocations. A write lock indicates that the method can only be invoked by one client at a time.

By default the value of the locking attribute is write. This can be changed by using the Lock annotation, which can be applied to a class, a business interface, or to a method. As usual, the value defined at the class level applies to all relevant methods unless a method has its own annotation.

Whenever a method with write locking has concurrent accesses, the container allows one of them to execute it and holds the other ones until the method becomes available. The clients on hold will wait indefinitely, unless the AccessTimeout annotation is used, which allows to define a maximum time (in milliseconds) that a client will wait, throwing a ConcurrentAccessTimeoutException as soon as the timeout is reached.






Following is presented a number of examples, illustrating the use of CMC singleton beans. Singleton A is explicitly defined as a CMC, even though it is not necessary because that is the default concurrency strategy. Singleton B does not define any concurrency strategy, which means that it is a CMC, and defines that the exposed methods make use of write locks. Like it happens with singleton A, singleton B would not need the use of the Lock annotation because by default all CMCs use a write lock. Singleton C uses read locks for all methods. The same for singleton D, with the difference that the method sayBye will have a write lock. Finally, singleton E makes use of write locks to all relevant methods, and any blocked client will get a ConcurrentAccessTimeoutException after being on hold for 10 seconds.

@Singleton
@ConcurrencyManagement(CONTAINER) 
public class A { (...) }


@Singleton
@Lock(WRITE)
public class B { (...) }


@Singleton
@Lock(READ)
public class C { (...) }


@Singleton
@Lock(READ)
public class D { 
(...)
@Lock(WRITE)
public String sayBye() { (...) }
(...)
 }

Example:

```java
import java.io.FileWriter; 
import java.io.IOException; 
import java.text.SimpleDateFormat; 
import java.util.Date; 
import javax.annotation.PostConstruct; 
import javax.annotation.PreDestroy; 
import javax.ejb.Lock; 
import javax.ejb.LockType; 
import javax.ejb.Singleton; 

@Singleton 
public class SistemaDeLog { 
    private FileWriter writer; 

    private enum Nivel { 
        DEBUG, INFO, ERROR 
    } 

    @PostConstruct 
    protected void inicializar() throws IOException { 
        writer = new FileWriter("aplicacion.log", true); 
    } 
     
    @PreDestroy 
    protected void detener() throws IOException { 
        writer.flush(); 
        writer.close(); 
    } 

    @Lock(LockType.WRITE) 
    public void debug(String mensaje) { 
        escribirMensajeEnArchivo(Nivel.DEBUG, mensaje); 
    } 

    @Lock(LockType.WRITE) 
    public void info(String mensaje) { 
        escribirMensajeEnArchivo(Nivel.INFO, mensaje); 
    } 

    @Lock(LockType.WRITE) 
    public void error(String mensaje) { 
        escribirMensajeEnArchivo(Nivel.ERROR, mensaje); 
    } 

    private void escribirMensajeEnArchivo(Nivel nivel, String mensaje) { 
        String cabecera = generarCabecera(nivel); 
        try { 
            writer.write(cabecera + mensaje + "\n"); 
        } catch (IOException ioe) { 
            throw new RuntimeException(ioe); 
        } 
    } 
     
    private String generarCabecera(Nivel nivel) { 
        String fechaMasHoraActual = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss").format(new Date()); 
        StringBuilder cabecera = new StringBuilder(); 
        cabecera.append("["); 
        cabecera.append(nivel.name()); 
        cabecera.append("] "); 
        cabecera.append(fechaMasHoraActual); 
        cabecera.append(" - "); 
         
        return cabecera.toString(); 
    } 
}
```


@Singleton
@AccessTimeout(10000)
public class E { (...) }


En caso de clustering, habrá una instancia del singleton por cada JVM donde la aplicación se despliega. Hasta EJB 3, cualquier excepción sistema lanzado por un EJB causaría la instancia respectiva a ser descartada. Esto no se aplica a Singletons, ya que deben permanecer activa hasta el cierre de la aplicación.

Por tanto, cualquier excepción del sistema lanzado en un método de negocios o de una devolución de llamada no causa la instancia que sea destruido. 

Al igual que ocurre con los stateless, los singletons se pueden exponer como servicios web.
