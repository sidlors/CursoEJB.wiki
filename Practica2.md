#Practica 2

##Formas de Acceder a un EJB

1.- Vamos a correr maven para crear nuevamente nuestro proyecto a partir del [arquetipo _Certificatic_](https://github.com/sidlors/CursoEJB/tree/master/02-JavaEE#crear-proyectos)

``
C:\Users\juanmanuel\PracticasEJB\CursoEJB\04-AccessSB\practicas>mkdir practica2
``

Con las siguientes coordenadas

```
Define value for property 'groupId': : mx.certificatic.curso.ejb.practicas
Define value for property 'artifactId': : practica2-ear
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.curso.ejb.practicas: : mx.certificatic.curso.ejb.practica2
```

2.- Importamos a Eclipse este proyecto, eliminando el anterior para que no nos marque que ya existen los módulos en el workspace

![](http://snag.gy/oe8hl.jpg)

3.- Creamos un nuevo EJB

![](http://snag.gy/TyAwh.jpg)


Los datos del ejb son los siguientes

```
package: com.certificatic.practica2.ejb
Class Name: CalculaMediaBean

```
Palomeamos solo las opciones Remote y Local

Luego Finish

![](http://snag.gy/d5DVQ.jpg)

###Nuestro Bean de Negocio y una excepcion

La excepción (Recuerda usar copy & paste para crear paquete y clase al vuelo ;) ) :

```java
package com.certificatic.practica2.excepciones;

public class EstadisticaExcepcion extends RuntimeException {

	/**
	 * 
	 */
	private static final long serialVersionUID = 323485848907449553L;

	public EstadisticaExcepcion(String string) {
		super(string);
	}

}
```

Vamos a creaer un bean cuyo servicio es calcular la media aritmetica de una lista de numeros double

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

###Pruebas Unitarias Sobre EJB'S


Una de las mayores quejas de los desarrolladores es que los ejb son dificiles de probar unitariamente, recordando que una prueba unitaria quiere decir: 

> En programación, una prueba unitaria es una forma de comprobar el correcto funcionamiento de un módulo de código. Esto sirve para asegurar que cada uno de los módulos funcione correctamente por separado. Luego, con las Pruebas de Integración, se podrá asegurar el correcto funcionamiento del sistema o subsistema en cuestión.
[wikipedia](http://es.wikipedia.org/wiki/Prueba_unitaria)

Para ello agregaremos 2 dependecias al pom de ejb.

```xml
<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.openejb</groupId>
			<artifactId>tomee-embedded</artifactId>
			<version>1.0.0</version>
			<scope>test</scope>
		</dependency>
```

Ahora vamos a realizar un llamado remoto al **Saludaejb**





Creamos un nuevo proyecto maven con el _wizard_ de eclipse

![](http://snag.gy/zEXQQ.jpg)


Usamos el _wizard_ para cargar los arquetipos de maven central y seleccionamos el java 1.6 (notese la primer diferencia con respecto al proyecto ejb-practica que acabamos de probar)

![](http://snag.gy/zrofR.jpg)


Las nuevas coordenadas de este proyecto serán:


![](http://snag.gy/x9SLf.jpg)

ahora creamos una clase **RemoteTest.java** con el siguiente código:

```java
package com.certificatic.practica2.ejb;

import java.util.Properties;

import javax.naming.InitialContext;
import javax.naming.NamingException;

import com.certificatic.practica1.ejb.remote.SaludaEJBRemote;

public class RemoteTest {
	
	
	public static void main(String[] args) {
		
		Properties prop = new Properties();
		InitialContext ctx= null;
        prop.put("org.omg.CORBA.ORBInitialHost","localhost"); 
        prop.put("org.omg.CORBA.ORBInitialPort","3700");
        prop.put("java.naming.factory.initial","com.sun.enterprise.naming.SerialInitContextFactory");
        prop.put("java.naming.factory.url.pkgs","com.sun.enterprise.naming");
        prop.put("java.naming.factory.state","com.sun.corba.ee.impl.presentation.rmi.JNDIStateFactoryImpl");
        try {
			ctx = new InitialContext(prop);
			SaludaEJBRemote remoteEJB=(SaludaEJBRemote)ctx.lookup("java:global/practica1-ejb-ear/practica1-ejb-ejb-1.0-SNAPSHOT/SaludaEJB!com.certificatic.practica1.ejb.remote.SaludaEJBRemote");
			System.out.println(remoteEJB.saludaMundo("Ducke"));
			
		} catch (NamingException e) {
			System.out.println(e.getMessage());
		}
	}

}
```
Aquí viene la parte donde la portabilidad queda en entredicho, ya que necesitamos la librería de GF para que funcione correctamente el lookup en el JNDI ya que dicha librería no es "libre" y no la podemos agregar con maven a nuestro proyecto, quedando asi:

![](http://snag.gy/NLegV.jpg)

con lo que tendremos la siguiente salida de consola:

    9/03/2015 08:14:02 PM com.sun.enterprise.v3.server.CommonClassLoaderServiceImpl findDerbyClient INFO:Cannot find javadb client jar file, derby jdbc driver will not be available by default.
    Hola Ducke


###Agregar Testing sources

Vamos a agregar carpetas de recursos a nuestro proyecto de tal manera que quede asi:

![](http://snag.gy/QOQ44.jpg)

Creamos un ejb de interfaz beanLocal **CalculaMediaBean.java** :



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