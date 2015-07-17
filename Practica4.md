###Practica 4


### Creacion de un Singleton Java Bean


###0.1 Create un proyecto desde nuestro arquetipo 1 :+1: 

USER_HOME\06-Singleton


>mvn archetype:generate -DarchetypeCatalog=local

```
1: local -> mx.certificatic.practicas:archetype-certificatic-archetype (archetype-certificatic-archetype)
2: local -> mx.certificatic.practicas:archetype-certificatic-final-archetype (archetype-certificatic-final-archetype)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 1
Define value for property 'groupId': : mx.certificatic.practicas
Define value for property 'artifactId': : practica-4
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.practicas: :
Confirm properties configuration:
groupId: mx.certificatic.practicas
artifactId: practica-4
version: 1.0-SNAPSHOT
package: mx.certificatic.practicas
 Y: :

```


###1) Ahora vamos a crear una nueva clase, nota el paquete que vamos a crearle también.

![](http://snag.gy/JsN0M.jpg)

Ahora el código de este singleton:

```java
package com.certificatic.practica4.singleton;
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


###2) Haz Deploy de este servicio

![](http://snag.gy/UOPlH.jpg)




###3) Vamos a crear un cliente remoto para probar este servicio

![](http://snag.gy/rR7nZ.jpg)


###4) Creamos la clase con el código siguiente


![](http://snag.gy/7f8ht.jpg)

```java
/**
 * 
 */
package mx.certificatic.practica4.singleton.client;

import java.util.Properties;

import javax.naming.InitialContext;
import javax.naming.NamingException;

import mx.certificatic.practica4.singleton.SistemaDeLogRemote;

/**
 * @author jhernandezn
 *
 */
public class ClientSistemaDeLog {

	private SistemaDeLogRemote singletonWritter;

	/**
	 * @param args
	 */
	public static void main(String[] args) {
		Properties prop = new Properties();
		InitialContext ctx = null;
		prop.put("org.omg.CORBA.ORBInitialHost", "localhost");
		prop.put("org.omg.CORBA.ORBInitialPort", "3700");
		prop.put("java.naming.factory.initial",
				"com.sun.enterprise.naming.SerialInitContextFactory");
		prop.put("java.naming.factory.url.pkgs", "com.sun.enterprise.naming");
		prop.put("java.naming.factory.state",
				"com.sun.corba.ee.impl.presentation.rmi.JNDIStateFactoryImpl");

		ClientSistemaDeLog app = new ClientSistemaDeLog();
		try {
			ctx = new InitialContext(prop);
			app.singletonWritter = (SistemaDeLogRemote) ctx
					.lookup("java:global/jee-ear-1.0-SNAPSHOT/jee-ejb-1.0-SNAPSHOT/SistemaDeLog!mx.certificatic.practica4.singleton.SistemaDeLogRemote");
			app.escribeEnLog();
		} catch (NamingException e) {
			System.err.println(e.getMessage());
		}

	}

	public void escribeEnLog() {

		System.out.println(Thread.currentThread().getName());
		for (int i = 0; i < 10; i++) {
			new Thread("" + i) {
				public void run() {
					System.out.println("Thread: " + getName() + " running");
					singletonWritter.info("Mesaje de Informacion de "
							+ getName());
				}
			}.start();
		}

	}

}
```


###5) No olvides agregar la librería de Glassfish **gf-clien.jar**

![](http://snag.gy/5mWmk.jpg)


###6) Corre el cliente 

Los hilos estan en concurrencia, por lo tanto cada salida sera diferente

![](http://snag.gy/0Wia9.jpg)

###7) Debes de parar el server 

El log lo puedes encontrar en *C:\glassfish3\glassfish\bin* una vez que el server recibe la señal de que debe hacer shutdown el método @Predestroy  es ejecutado, este es el que hace flush y close del flujo para que sea vaciado al archivo físico en el filesystem que cada hilo0 escribio.

![](http://snag.gy/h7XaM.jpg)



Fin!!