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
import javax.ejb.ApplicationException;

@ApplicationException(rollback = true)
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
package com.certificatic.practica2.ejb;

import java.util.List;

import javax.ejb.Local;
import javax.ejb.LocalBean;
import javax.ejb.Remote;
import javax.ejb.Stateless;

import com.certificatic.practica2.excepciones.EstadisticaExcepcion;

/**
 * Session Bean implementation class CalculaMediaBean
 */
@Stateless
@Remote(CalculaMediaBeanRemote.class)
@Local(CalculaMediaBeanLocal.class)
@LocalBean
public class CalculaMediaBean  {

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

###Pruebas Unitarias Sobre EJB'S (Opcionalmente pero sumamente recomendable :+1: )


Una de las mayores quejas de los desarrolladores es que los ejb son difíciles de probar unitariamente.

> En programación, una prueba unitaria es una forma de comprobar el correcto funcionamiento de un módulo de código. Esto sirve para asegurar que cada uno de los módulos funcione correctamente por separado. Luego, con las Pruebas de Integración, se podrá asegurar el correcto funcionamiento del sistema o subsistema en cuestión.
[wikipedia](http://es.wikipedia.org/wiki/Prueba_unitaria)

Vamos a demostrar que dicha premisa es falsa, Para ello agregaremos 2 dependecias al pom de ejb.

```xml
...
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
....
```
Vamos a crear si es que no lo hemos hecho las carpetas de pruebas unitarias, recordando que es un estándar en maven que deba estar en la siguiente ruta del proyecto src/test/java

![](http://snag.gy/kyN0w.jpg)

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
import org.junit.AfterClass;
import org.junit.BeforeClass;
import org.junit.Test;
import com.certificatic.practica2.ejb.CalculaMediaBean;
import com.certificatic.practica2.ejb.CalculaMediaBeanLocal;
import com.certificatic.practica2.ejb.CalculaMediaBeanRemote;
import com.certificatic.practica2.excepciones.EstadisticaExcepcion;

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
    public void aritmeticMediaRemoteTest() throws NamingException {
        CalculaMediaBeanRemote calculatorRemoteBean = (CalculaMediaBeanRemote) ctx
                .lookup("java:global/jee-ejb/CalculaMediaBean!com.certificatic.practica2.ejb.CalculaMediaBeanRemote");


        List<Double> datos = new ArrayList<Double>();
        for (int i = 0; i < 10; i++) {

            datos.add(1.0);
        }

        double result = calculatorRemoteBean.calculaMediaAritmetica(datos);

        assertEquals(1.0, result, 0.0);

    }

    @Test
    public void aritmeticMediaLocalTest() throws NamingException {
    	CalculaMediaBeanLocal calculaMediaBeanLocal = (CalculaMediaBeanLocal) ctx
                .lookup("java:global/jee-ejb/CalculaMediaBean!com.certificatic.practica2.ejb.CalculaMediaBeanLocal");


        List<Double> datos = new ArrayList<Double>();
        for (int i = 0; i < 10; i++) {

            datos.add(1.0);
        }

        double result = calculaMediaBeanLocal.calculaMediaAritmetica(datos);

        assertEquals(1.0, result, 0.0);

    }


    @Test
    public void aritmeticMediaNoInterfaceTest() throws NamingException {
    	CalculaMediaBean calculatorBean = (CalculaMediaBean) ctx
                .lookup("java:global/jee-ejb/CalculaMediaBean");


        List<Double> datos = new ArrayList<Double>();
        for (int i = 0; i < 10; i++) {

            datos.add(1.0);
        }

        double result = calculatorBean.calculaMediaAritmetica(datos);

        assertEquals(1.0, result, 0.0);

    }

    @Test(expected=EstadisticaExcepcion.class)
    public void aritmeticExceptionTest() throws NamingException{

    	CalculaMediaBeanLocal calculaMediaBeanLocal = (CalculaMediaBeanLocal) ctx
                .lookup("java:global/jee-ejb/CalculaMediaBean!com.certificatic.practica2.ejb.CalculaMediaBeanLocal");

    	List<Double> datos = new ArrayList<Double>();

    	double result = calculaMediaBeanLocal.calculaMediaAritmetica(datos);

        assertEquals(1.0, result, 0.0);

    }

}

```

Corramos esta prueba (click derecho sobre el archivo run as...  Junit Test)

![](http://snag.gy/mjgcR.jpg)

Deberíamos tener la siguiente salida

![](http://snag.gy/0KbUk.jpg)

Y esto nos garantiza que la funcionalidad de nuestro servicio calcula media aritmética es correcto, ahora vamos a probarlo integralmente, es decir con una llamada RMI via el JNDI del servidor, para ellos debemos deplorar este ear compilandolo como lo hacíamos en la [practica1]()

Hacemos deploy en el server y vemos que nombre le dio a la interface remota


__________________________________________________________________________________________________

4.- Creamos un nuevo java app simple

![](http://snag.gy/vRpkj.jpg)


###Cliente Remoto
5.- Ahora creamos una clase **RemoteTest.java** con el siguiente código:

```java
package com.certificatic.practica2.ejb;

import java.util.ArrayList;
import java.util.List;
import java.util.Properties;

import javax.naming.InitialContext;
import javax.naming.NamingException;


public class RemoteTest {


    public static void main(String[] args) {

        Properties prop = new Properties();
        InitialContext ctx= null;
        List<Double>datos=new ArrayList<Double>();
        prop.put("org.omg.CORBA.ORBInitialHost","localhost");
        prop.put("org.omg.CORBA.ORBInitialPort","3700");
        prop.put("java.naming.factory.initial","com.sun.enterprise.naming.SerialInitContextFactory");
        prop.put("java.naming.factory.url.pkgs","com.sun.enterprise.naming");
        prop.put("java.naming.factory.state","com.sun.corba.ee.impl.presentation.rmi.JNDIStateFactoryImpl");

        for(int i=0;i<10;i++){

        	datos.add(1.0d);

        }

        try {
            ctx = new InitialContext(prop);
            CalculaMediaBeanRemote remoteEJB=(CalculaMediaBeanRemote)ctx.lookup("java:global/jee-ear/jee-ejb-1.0-SNAPSHOT/CalculaMediaBean!com.certificatic.practica2.ejb.CalculaMediaBeanRemote");
            System.out.println(remoteEJB.calculaMediaAritmetica(datos));

        } catch (NamingException e) {
            System.err.println(e.getMessage());
        }
    }

}
```
Aquí viene la parte donde la portabilidad queda en entredicho, ya que necesitamos la librería de GF para que funcione correctamente el lookup en el JNDI ya que dicha librería no es "libre" y no la podemos agregar con maven a nuestro proyecto, quedando asi:

![](http://snag.gy/NLegV.jpg)

con lo que tendremos la siguiente salida de consola:

    9/03/2015 08:14:02 PM com.sun.enterprise.v3.server.CommonClassLoaderServiceImpl findDerbyClient INFO:Cannot find javadb client jar file, derby jdbc driver will not be available by default.
    Hola Ducke


6)  Vamos a crear otro modulo maven para el mismo ear, esto con la finalidad de probar las inyecciones por @Resource

![](http://snag.gy/jKWEN.jpg)


7) Creamos un bean para la operación contra la base de datos llamado LibroDAO

![](http://snag.gy/L6EdJ.jpg)




FIN....