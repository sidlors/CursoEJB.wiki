###EJBContext

###¿Qué es un Contexto EJB? 


EJBContext es una interfaz implementada por el contenedor. Es una parte del contrato bean-contenedor. 

* Entity Contexto: Esta es una subclase de EJBContext que utilizan beans de entidad. 
* SessionContext: Los beans de sesión utilizan esta subclase. 
* MessageDrivenContext: Es usado en los MDB.

En sintesis: EJBContext: es un objeto que el contenedor nos proporciona información del contenedor, del cliente que  usa el bean y el mismo bean.

![](http://snag.gy/XJCiM.jpg)

Se puede acceder al EJBcontext con la anotación

@resource, de la siguiente manera:

```java
@Stateful
public class StatefulSession2Bean{
...
   @Resource
   private SessionContext sessionCtx;

...

}
```

###Sus implementaciones

![](http://snag.gy/Z5Bpc.jpg)


###Su uso

![](http://snag.gy/lRxga.jpg)


![](http://snag.gy/A8M0K.jpg)