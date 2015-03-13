#Practica 2

##Definición de un Arquetipo de Certificatic

Sin lugar a dudas fue un tremendo esfuerzo lograr un arquetipo en la [practica1](practica1) lo que nos hace desear una forma de este esfuerzo se automatice en un prototipo "personalizado" y solo ajustemos los cambios dependencias particulares en el resto de nuestras practicas.

La respuesta es si, para eso nos ayudaremos de maven, que entre sus muchas características esta la de definir nuestros propios arquetipos

Nos movemos al directorio donde tenemos nuestra practica1. y ahí con linea de comando corremos:

     mvn archetype:create-from-project -Darchetype.filteredExtensions=java

Luego nos movemos a la carpeta target que tiene la estructura de este arquetipo

    cd target/generated-sources/archetype/

Vamos a editar el pom de esta carpeta, para que no quede "casado" cada proyecto con el nombre de "practica1", así debe quedar:

    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"      xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

      <groupId>com.certificatic.practicas</groupId>
      <artifactId>practica-ejb-archetype</artifactId>
      <version>1.0-SNAPSHOT</version>
      <packaging>maven-archetype</packaging>

      <name>practica-ejb-archetype</name>

      <build>
        <extensions>
          <extension>
            <groupId>org.apache.maven.archetype</groupId>
            <artifactId>archetype-packaging</artifactId>
            <version>2.2</version>
          </extension>
        </extensions>

        <pluginManagement>
          <plugins>
            <plugin>
              <artifactId>maven-archetype-plugin</artifactId>
              <version>2.2</version>
            </plugin>
          </plugins>
        </pluginManagement>
      </build>
    </project>


Luego corremos:
    mvn install

Listo, nos movemos a la carpeta que contiene a la practica1  y creamos nuestra practica2 apartir de este nuevo arquetipo que acabamos de crear:

    mvn archetype:generate -DarchetypeCatalog=local

Nos da las opciones que podemos tomar de nuestro repositorio

    [INFO] No archetype defined. Using maven-archetype-quickstart (org.apache.maven.archetypes:maven-archetype-quickstart:1.0)
    Choose archetype:
    1: local -> com.certificatic.practicas:practica-ejb-archetype (practica1-ejb-archetype)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): :

Damos en opcion 1:

    Define value for property 'groupId': : com.certificatic.practicas
    Define value for property 'artifactId': : practica2-ejb
    Define value for property 'version':  1.0-SNAPSHOT: :
    Define value for property 'package':  com.certificatic.practica: :com.certificatic.practicas.practica2
    Confirm properties configuration:
    groupId: com.certificatic.practicas
    artifactId: practica2-ejb
    version: 1.0-SNAPSHOT
    package: com.certificatic.practicas.practica2
    Y: :

Esta listo para importarlo y trabajar

![](http://snag.gy/ylCHn.jpg)


###Agregar Testing sources

Vamos a agregar carpetas de recursos a nuestro proyecto de tal manera que quede asi:

![](http://snag.gy/QOQ44.jpg)

Creamos un ejb de interfaz beanLocal **CalculaMediaBean.java** :

```java
package com.certificatic.practica2.ejb.local;

import java.util.List;

import javax.ejb.LocalBean;

import com.certificatic.practica2.exception.EstadisticaExcepcion;

/*
 * Es la anotación que nos dice que el EJB
 * será del tipo local-no-interface y es opcional.
 **/
@LocalBean
@Stateless
public class CalculaMediaBean {

	public Double calculaMediaAritmetica(List<Double> datos) {
		
		if(datos==null || datos.size()==0){
			
			throw new EstadisticaExcepcion("Datos de lista nulos");
		}

		double acum = 0.0d;
		for (Double dato : datos) {
			acum += dato;
		}

		return acum / (double) datos.size();
	}

}

```

y una exception personalizada, **EstadisticaExcepcion.java** :

```java
package com.certificatic.practica2.exception;


public class EstadisticaExcepcion extends RuntimeException{

	/**
	 * 
	 */
	private static final long serialVersionUID = -8432272324604641295L;
	
	public EstadisticaExcepcion() {
	 super();
	}
	
	public EstadisticaExcepcion(String menssage) {
		 super(menssage);
	}
	
	public EstadisticaExcepcion(String menssage,Throwable cause) {
		 super(menssage,cause);
	}
	
	
	
}
```


Vamos a probar este servicio en una ¡¡prueba unitaria!! con jUNIT, damos click dererecho sobre el ejb -> new y tecleamos junit -> jUnit test case

![](http://snag.gy/pmScK.jpg)

Siguiente

![](http://snag.gy/uqyU8.jpg)


El dodigo de **CalculaMediaBeanTest.java** :+1: 

```java
package com.certificatic.practica2.test;

import static org.junit.Assert.*;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.ejb.embeddable.EJBContainer;
import javax.naming.Context;
import javax.naming.NamingException;

import com.certificatic.practica2.ejb.CalculaMediaBean;

import org.junit.AfterClass;
import org.junit.BeforeClass;
import org.junit.Test;

public class CalculaMediaBeanTest {

	private static EJBContainer ejbContainer;
	private static Context ctx;

	@BeforeClass
	public static void beforeClass() {

		Map<String, Object> properties = new HashMap<String, Object>();
		properties.put(
				"org.glassfish.ejb.embedded.glassfish.installation.root",
				"./src/test/resources/glassfish");
		ejbContainer = EJBContainer.createEJBContainer(properties);
		ctx = ejbContainer.getContext();

		System.out.println("Starting the container");

	}

	@AfterClass
	public static void afterClass() {

		ejbContainer.close();
		System.out.println("Closing the container");

	}

	@Test
	public void aritmeticMediaTest() throws NamingException {
		CalculaMediaBean calculatorBean = (CalculaMediaBean) ctx
				.lookup("java:global/classes/CalculaMediaBean");
		

		List<Double> datos = new ArrayList<Double>();
		for (int i = 0; i < 10; i++) {

			datos.add(1.0);
		}
		double expResultado = 1.0d;
		double result = calculatorBean.calculaMediaAritmetica(datos);
		
		assertEquals(1.0, result, 0.0);
		
	}

}
```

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
