##Objetivos

* Introducción a Servicios de Timers 
* Examinar los tipos de Timers 
* Creación de un Objeto Timers
* Gestión de un Timer  
* Revisar el servicio Timer

###Justificación

Existen varias aplicaciones que tienen requerimientos guiados por el tiempo. Por mucho tiempo se ignoraron estas necesidades, forzando a los desarrolladores a utilizar soluciones no estándar como Quartz o Flux. EJB 2.1 introdujo el concepto de Timer Service, pero tenía varias limitaciones.


### Timer-Service

* Es un método que ejecuta una tarea cada cierto tiempo

* Para implementar un «Time Service» se pueden utilizar en los beans: Steless Bean , Singleton, o MDB

* Se puede crear un «Time Service» con implementando la interfaz **TimedObject** o utilizando las anotación

![](http://snag.gy/n81YK.jpg)

##Tipos de Time Services


  1. Non-interval timer notification
  2. Interval timer notification
  3. Calendar-based schedule timer notification (Nuevo en EJB 3.1)


###Non-Interval

El timer Non-Interval se pueden representar mediante el uso de un tiempo absoluto en el futuro (utilizando un objeto java.util.Date) o un intervalo de retardo. Contadores de tiempo de intervalo para no resultan en una sola notificación del método de devolución de llamada del temporizador. Contadores de tiempo de notificación para no intervalo son temporizadores de eventos individuales. Después de que expire un temporizador de eventos, que ya no se considera un contador de tiempo válido en el contexto de un TimerService. Esto significa que después de que expire un temporizador de eventos, no puede ser cambiada o cancelada

###Interval timer notification

Se utiliza este tipo de temporizador cuando la devolución de llamada temporizador debe ser invocado en un momento específico en el futuro. Para crear un timer notificación absoluta de tiempo, se utiliza el método *createTime* de la interface TimerService:

```java
createTimer (Date caducidad,Serializable info)
```

###Calendar-based schedule timer notification


###Crear un Timer Service


![](http://snag.gy/2vFGt.jpg)


@Timeout y @Schedule

Con EJB 3.1 la situación cambia para mejor. Hay dos formas de crear timers:

  1. Programáticamente, usando la interfaz TimerService ya existente. La interfaz fue mejorado desde la versión 2.1 para brindar más flexibilidad al crear timers.
  
  2. Declarativamente, usando anotaciones o en el descriptor de despliegue. De esta manera se puede definir un timer de manera estática para que sea creado automáticamente durante el inicio de la aplicación.


La anotación @Schedule se utiliza para crear un timer de forma automática, y toma como parámetro el timeout correspondiente a la ejecución. Esta anotación se aplica al método que será utilizado como callback del timeout. En el siguiente ejemplo se definen dos timers, uno que expira cada lunes a la medianoche y el otro que expira el último día de cada mes.

```java
@Stateless
public class TimerEJB { 
 
    @Schedule(dayOfWeek="Mon")
    public void itIsMonday(Timer timer) { (...) }
 
    @Schedule(dayOfMonth="Last")
    public void itIsEndOfMonth(Timer timer) { (...) }
 
}
```

Un método puede estar anotado con más de un timer, como se ve a continuación, en donde se definen dos timers para el método mealTime, uno de los cuales expira todos los días a la 1pm y el otro expira a las 8pm.

```java
@Stateless
public class MealEJB { 
 
    @Schedules(
    {    @Schedule(hour="13"),
         @Schedule(hour="20")
    }  
    public void mealTime(Timer timer) { (...) }
 
}
```

Tanto los timers automáticos como programáticos pueden ser persistentes (predeterminado) o no-persistentes. Los timers 
  * No-persistentes no sobreviven a un apagado de la aplicación o una caida del contenenedor.
  * La persistencia puede definirse usando el atributo persistente de la anotación, o pasando la clase TimerConfig como parámetro del método createTimer en la interfaz TimerService. Se mejoró a la interfaz Timer para incluir el método isPersistent.

Un timer no-persistente creado automáticamente obtiene un timer nuevo creado para cada JVM sobre el contenedor que está desplegado.

**La firma del método callback de timeout puede ser alguno de los siguientes: void (Timer timer) o void ().**

En cuanto al timer en si mismo hubo muchas mejoras. La expresión de timeout utiliza una sintaxis similar al del comando UNIX cron. Hay ocho atributos que pueden usarse en estas expresiones:

<table width="644" cellspacing="0" cellpadding="4" bordercolor="#000000" border="1">
    <colgroup><col width="128">   <col width="319">   <col width="171">
    </colgroup><tbody>
        <tr valign="top">
            <td width="128">
            <p align="center"><strong>Atributo </strong></p>
            </td>
            <td width="319">
            <p align="center"><strong>Valores permitidos<br>
            </strong></p>
            </td>
            <td width="171">
            <p align="center"><strong>Ejemplo</strong></p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>second</p>
            </td>
            <td width="319">
            <p>[0, 59]</p>
            </td>
            <td width="171">
            <p>second = "10"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>minute</p>
            </td>
            <td width="319">
            <p>[0, 59]</p>
            </td>
            <td width="171">
            <p>minute = "30"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>hour</p>
            </td>
            <td width="319">
            <p>[0, 23]</p>
            </td>
            <td width="171">
            <p>hour = "10"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>dayOfMonth</p>
            </td>
            <td width="319">
            <p>- [1, 31] - día del mes</p>
            <p>- Last - último día del mes</p>
            <p>-  -[1, 7] - cantidad de días antes del fin de mes</p>
            <p>- {"1st", "2nd", "3rd", "4th", "5th", ..., "Last"} {"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}- identifica una única ocurrencia en el mes</p>
            </td>
            <td width="171">
            <p>dayOfMonth = "3"</p>
            <p>dayOfMonth = "Last"</p>
            <p>dayOfMonth = "-5"</p>
            <p>dayOfMonth = "1st Tue"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>month</p>
            </td>
            <td width="319">
            <p>- [1, 12] - día del mes</p>
            <p>- {"Jan", "Feb", "Mar", "Apr",        "May", "Jun", "Jul", "Aug", "Sep", "Oct",        "Nov", "Dec"}- nombre del mes</p>
            </td>
            <td width="171">
            <p>month = "7"</p>
            <p>month = "Jan"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>dayOfWeek</p>
            </td>
            <td width="319">
            <p>- [0, 7]- día de la semana en donde 0 y 7 representan al domingo</p>
            <p>- {"Sun", "Mon", "Tue", "Wed",        "Thu", "Fri", "Sat"}- nombres de la semana</p>
            </td>
            <td width="171">
            <p>dayOfWeek = "5"</p>
            <p> </p>
            <p>dayOfWeek = "Wed"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>year</p>
            </td>
            <td width="319">
            <p>año calendario de cuatro dígitos</p>
            </td>
            <td width="171">
            <p>year = "1978"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>timezone</p>
            </td>
            <td width="319">
            <p>código de la zona horaria</p>
            </td>
            <td width="171">
            <p>timezone = "America/New_York"</p>
            </td>
        </tr>
    </tbody>
</table>

Los valores provistos para cada atributo pueden expresarse en diferentes formas:

<table width="644" cellspacing="0" cellpadding="4" bordercolor="#000000" border="1">
    <colgroup><col width="128">   <col width="319">   <col width="171">
    </colgroup><tbody>
        <tr valign="top">
            <td width="128">
            <p align="center"><strong>Tipo de expresión</strong></p>
            </td>
            <td width="319">
            <p align="center"><strong>Descripcion</strong></p>
            </td>
            <td width="171">
            <p align="center"><strong>Ejemplo</strong></p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>Valor único</p>
            </td>
            <td width="319">
            <p>Restringe al atributo a un único valor</p>
            </td>
            <td width="171">
            <p>dayOfWeek = "Wed"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>Comodín</p>
            </td>
            <td width="319">
            <p>Representa todos los valores posibles para el atributo</p>
            </td>
            <td width="171">
            <p>month = "*"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>Lista</p>
            </td>
            <td width="319">
            <p>Restringe al atributo a dos o más valores permitidos, separados por coma</p>
            </td>
            <td width="171">
            <p>DayOfMonth = "3,10,23"</p>
            <p>dayOfWeek = "Wed,Sun"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>Rango</p>
            </td>
            <td width="319">
            <p>Restringe al atributo a un rango inclusivo de valores</p>
            </td>
            <td width="171">
            <p>year = "1978-1984"</p>
            </td>
        </tr>
        <tr valign="top">
            <td width="128">
            <p>Incrementos</p>
            </td>
            <td width="319">
            <p>Define una expresión x/y donde el atributo está restringido a cada valor y dentro del conjunto de valores permitidos, comenzando al momento x</p>
            </td>
            <td width="171">
            <p>second = "*/10" - cada 10 segundos</p>
            <p>hour = "12/2"- cada dos horas comenzando al mediodía</p>
            </td>
        </tr>
    </tbody>
</table>


Aquí unos Ejemplos de la sintaxis:

```java

//Todos los martes a las 7.30am 
@Schedule(hour = "7", minute = "30",  dayOfWeek = "Tue")

//De lunes a viernes, a las 7, 15 y 20 horas
@Schedule(hour = "7, 15, 20", dayOfWeek = "Mon-Fri")

//Cada hora de los domingos
@Schedule(hour = "*", dayOfWeek = "0")

//Último viernes de diciembre, a las 12
@Schedule(hour = "12", dayOfMonth = "Last Fri", month="Dec")

//Tres días antes del fin de mes, para cada mes del 2009, a las 8pm
@Schedule(hour = "20", dayOfMonth = "-3", year="2009")

//Cada 5 minutos de todas las horas, comenzando a las 3pm
@Schedule(minute = "*/5", hour = "15/1")
```



###"Notas Arquitectónicas"

Cada anotación Schedule para los timers persistentes se corresponde con un único timer, sin importar la cantidad de JVM sobre las cuales está distribuida la aplicación. Esto tiene un impacto importante sobre cómo se usan los timers en un ambiente con clusters. Supongamos que una aplicación necesita mantener un timer activo apuntando al siguiente evento activo. El timer se actualiza a medida que aparecen nuevos eventos. Antes de EJB 3.1 esto era relativamente fácil de lograr usando el TimerService, a menos que la aplicación estuviera desplegada en más de una JVM. En ese caso, cuando un timer se creataba en una JVM no era visible en el resto de las JVMs. Esto significaba que debía adoptarse alguna estrategia para hacer visible al timer a las otras JVMs. Y hacer esto ocasionaba que el código tomara conocimiento del entorno en donde era desplegado, lo cual es una mala práctica. **Con EJB 3.1 el desarrollador no tiene que preocuparse si la aplicación se despliegue en muchas JVM, ya que la coordinación la realiza el contenedor.**