###Practica 4


### Creacion de un Singleton Java Bean

vamos a crear una nueva clase, nota el paquete que vamos a crearle tambien.

![](http://snag.gy/JsN0M.jpg)

Ahora el código de este singleton:

```java
package com.certificatic.practica2.singleton;

import javax.ejb.ConcurrencyManagement;
import javax.ejb.ConcurrencyManagementType;
import javax.ejb.LocalBean;
import javax.ejb.Singleton;

import org.apache.log4j.Logger;

@LocalBean
@ConcurrencyManagement(ConcurrencyManagementType.CONTAINER)
@Singleton
public class EjbSingletonEjemplo {

    
	private static final Logger logger = Logger
			.getLogger(EjbSingletonEjemplo.class);


    public void compra(){
        logger.info("Se inicia venta de boleto");
        try {
            Thread.sleep(10000);
        } catch (InterruptedException ex) {
        	logger.info(ex.getMessage());
        }
        logger.info("Termina venta");
    }
}
```

Como nos marca un error por la librería de Log4J, lo resolvemos desde eclipse, 


![](http://snag.gy/VWPrM.jpg)


