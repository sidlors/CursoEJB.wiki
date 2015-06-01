#Practica1

## Instaladores Previos
* [JDK 7](http://www.oracle.com/technetwork/es/java/javase/downloads/jdk7-downloads-1880260.html)
* [GlassFish 3.1](http://download.java.net/glassfish/3.1.2/release/glassfish-3.1.2.zip)
* [Maven](http://apache.webxcreen.org/maven/maven-3/3.2.5/binaries/apache-maven-3.2.5-bin.zip)
* [Eclipse](https://www.eclipse.org/downloads/)
* [Git](http://git-scm.com/download/win)

##Pasos previos

* 1) "_Setteamos_" las variables 
     **%JAVA_HOME%  %M2_HOME% %GIT_HOME% %GLASSFISH_HOME%**
* 2) Agregamos estas variables + \bin  al path del sistema 
* 3) Creamos nuestra cuenta [github](https://github.com)
* 4) Creamos un repository git.
* 5) clonamos en %USER_HOME%\git dicho proyecto

    **%USER_HOME%\git> git clone [url]**
* 6) Les recomiendo instalar los plugins de JbossTools
En eclipse vayan al menú Help -> Eclipse MarketPlace
Buscamos Jboss Tools (seleccionamos de acuerdo a la versión de nuestro eclipse)

![JbossTools](http://snag.gy/7mkBU.jpg)

Instalamos, nos va pedir reiniciar el IDE y listo ya tenemos herramientas interesantes para desarrollar


##Creación del proyecto a partir del arquetipo certificatic

Corremos en linea de comando (les recomiendo [emu64](http://sourceforge.net/projects/conemu/)) corremos el comando que teníamos en la practica example()


##Importación del Arquetipo a eclipse

Abrimos eclipse, damos en file -> import... -> Existing Maven Projects



Localizamos el proyecto que en el paso anterior creamos con línea de comandos

![import](http://snag.gy/ckKuQ.jpg)

Con lo cual tendriamos una estructura asi

```
C:.
├───jee-ear
│   ├───META-INF
│   ├───src
│   │   └───main
│   │       ├───application
│   │       └───resources
├───jee-ejb
│   ├───ejbModule
│   │   └───META-INF
│   ├───src
│   │   ├───main
│   │   │   └───java
│   │   │       └───mx
│   │   │           └───certificatic
│   │   │               └───ejb
│   │   └───test
│   │       └───java
└───jee-war
    ├───src
    │   ├───main
    │   │   ├───java
    │   │   │   └───com
    │   │   │       └───certificatic
    │   │   │           └───practica1
    │   │   │               └───servlet
    │   │   └───webapp
    │   │       └───WEB-INF
    │   │           └───lib
    │   └───test
    │       └───java
    └───WebContent
        ├───META-INF
        └───WEB-INF
            └───lib
```
El pom padre nos debe quedar de la siguiente forma:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>


	<groupId>mx.certificatic.curso.ejb.practica1</groupId>
	<artifactId>practica1-ear</artifactId>
	<version>1.0-SNAPSHOT</version>
	<packaging>pom</packaging>
	<name>Arquetipo de Certificatic</name>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
	</properties>

	<dependencies>
		<dependency>
			<groupId>javax</groupId>
			<artifactId>javaee-api</artifactId>
			<version>6.0</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.slf4j</groupId>
			<artifactId>slf4j-api</artifactId>
			<version>1.7.2</version>
		</dependency>
		<dependency>
			<groupId>org.slf4j</groupId>
			<artifactId>slf4j-log4j12</artifactId>
			<version>1.7.2</version>
		</dependency>
		<dependency>
			<groupId>log4j</groupId>
			<artifactId>log4j</artifactId>
			<version>1.2.14</version>
		</dependency>
	</dependencies>

	<build>
		<pluginManagement>
			<plugins>
				<plugin>
					<artifactId>maven-compiler-plugin</artifactId>
					<version>2.3.2</version>
					<configuration>
						<source>1.7</source>
						<target>1.7</target>
					</configuration>
				</plugin>
			</plugins>
		</pluginManagement>
	</build>



	<modules>
		<module>jee-ear</module>
		<module>jee-ejb</module>
		<module>jee-war</module>
	</modules>
</project>
```
El pom del modulo ear:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<artifactId>practica1-ear</artifactId>
		<groupId>mx.certificatic.curso.ejb.practica1</groupId>
		<version>1.0-SNAPSHOT</version>
	</parent>

	<artifactId>jee-ear</artifactId>
	<packaging>ear</packaging>
	<name>Java Enterprise Application JEE 6</name>

	<dependencies>
		<dependency>
			<groupId>${project.parent.groupId}</groupId>
			<artifactId>jee-ejb</artifactId>
			<version>${project.parent.version}</version>
			<type>ejb</type>
		</dependency>
		<dependency>
			<groupId>${project.parent.groupId}</groupId>
			<artifactId>jee-war</artifactId>
			<version>${project.parent.version}</version>
			<type>war</type>
		</dependency>

	</dependencies>

	<build>
		<plugins>
			<plugin>
			<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-ear-plugin</artifactId>
				<version>2.6</version>			
				<configuration>			
					<defaultLibBundleDir>APP-INF/lib</defaultLibBundleDir>
					<generateApplicationXml>true</generateApplicationXml>
					<version>6</version>
					<modules>
						<ejbModule>
							<groupId>mx.certificatic.curso.ejb.practica1</groupId>
							<artifactId>jee-ejb</artifactId>
						</ejbModule>
						<webModule>
							<groupId>mx.certificatic.curso.ejb.practica1</groupId>
							<artifactId>jee-war</artifactId>
							<contextRoot>/web</contextRoot>
						</webModule>
					</modules>
				</configuration>
			</plugin>
		</plugins>		
	</build>
</project>

```

EL pom del proyecto ejb:

```xml

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<artifactId>practica1-ear</artifactId>
		<groupId>mx.certificatic.curso.ejb.practica1</groupId>
		<version>1.0-SNAPSHOT</version>
	</parent>

	<artifactId>jee-ejb</artifactId>
	<packaging>ejb</packaging>

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-ejb-plugin</artifactId>
				<version>2.3</version>
				<configuration>
					<ejbVersion>3.1</ejbVersion>
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
						</manifest>
					</archive>
				</configuration>
			</plugin>
		</plugins>

	</build>
</project>

```

El pom del proyecto war

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<artifactId>practica1-ear</artifactId>
		<groupId>mx.certificatic.curso.ejb.practica1</groupId>
		<version>1.0-SNAPSHOT</version>
	</parent>

	<artifactId>jee-war</artifactId>
	<packaging>war</packaging>

	<dependencies>
		<dependency>
			<groupId>${project.parent.groupId}</groupId>
			<artifactId>jee-ejb</artifactId>
			<version>${project.parent.version}</version>
			<type>ejb</type>
			<scope>provided</scope>
		</dependency>
	</dependencies>


	<build>
		<finalName>boveda-personal-ws</finalName>

		<plugins>
			<plugin>
				<artifactId>maven-war-plugin</artifactId>
				<version>2.1.1</version>
				<configuration>
					<!-- Java EE 6 doesn't require web.xml, Maven needs to catch up! -->
					<failOnMissingWebXml>false</failOnMissingWebXml>
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
						</manifest>
					</archive>
				</configuration>
			</plugin>

		</plugins>
	</build>

</project>

```



Finalmente mapeamos una carpeta muy importante del ear dando click derecho sobre el y damos la opción add

![](http://snag.gy/ZgXFz.jpg)

###Crear Un Ejb

Click derecho sobre el modulo ejb damos crear nuevo ejb

![](http://snag.gy/J0FyL.jpg) 

###Local Interface
El código de **SaludaEJBLocal.java** :

```java
    package com.certificatic.practica1.ejb.local;
    import javax.ejb.Local;

    @Local
    public interface SaludaEJBLocal {
	
	public String saludaMundo(String nombre);
    }
```

###Remote Interface

El código de **SaludaEJBRemote.java** :

```java
    package com.certificatic.practica1.ejb.remote;
    import javax.ejb.Remote;

    @Remote
    public interface SaludaEJBRemote {	
	
	public String saludaMundo(String nombre);
    }
```
El código de **SaludaEJB.java**

```java
    package com.certificatic.practica1.ejb;
    import com.certificatic.practica1.ejb.local.SaludaEJBLocal;
    import com.certificatic.practica1.ejb.remote.SaludaEJBRemote;
    import javax.ejb.LocalBean;
    import javax.ejb.Stateless;
    /**
    * Session Bean implementation class SaludaEJB
    */
    @Stateless
    @LocalBean
    public class SaludaEJB implements SaludaEJBRemote, SaludaEJBLocal {

	@Override
	public String saludaMundo(String nombre) {

		return "Hola "+nombre;
	}
    }
```
Sobre el proyecto damos click derecho  run as->  maven build

![](http://snag.gy/wBDJ8.jpg)


Vamos a correr el maven de eclipse con lo siguiente:

    clean -X compile install

![](http://snag.gy/NJQfy.jpg)

En la salida de la consola de eclipse tendríamos que tener lo siguiente:

    [INFO] 
    [INFO] practica-ejb Parent .............................. SUCCESS [  0.777 s]
    [INFO] practica-ejb EJB module .......................... SUCCESS [  3.033 s]
    [INFO] practica-ejb Web module .......................... SUCCESS [  1.035 s]
    [INFO] practica-ejb EAR module .......................... SUCCESS [  0.883 s]
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 6.338 s (Wall Clock)
    [INFO] Finished at: 2015-03-08T18:06:56-06:00
    [INFO] Final Memory: 17M/205M
    [INFO] ------------------------------------------------------------------------

##Agregar Servidor Glassfish 3.1

En la ventana de servidores damos nuevo servidor

![](http://snag.gy/WXPpD.jpg)

Damos la direccion del GF 

![](http://snag.gy/M4G6E.jpg)

Inciamos el server

![](http://snag.gy/i8jSp.jpg)

Finalmente agregamos el proyecto que acabamos de crear, dando click derecho sobre el server -> add...

![](http://snag.gy/Zqlam.jpg)

si todo va bien en la consola vemos el log de GlassFish, damos click derecho sobre el servidor, glassfish -> view log

![](http://snag.gy/g9cDu.jpg)


Y en la consola debemos ver un mensaje más o menos así:

    2015-03-08T22:06:27.663-0600|Información: EJB5181:Portable JNDI names for EJB SaludaEJB:         [java:global/practica1-ejb-ear/practica1-ejb-ejb-1.0-SNAPSHOT/SaludaEJB!com.certificatic.practica1.ejb.remote.SaludaEJBRemote, java:global/practica1-ejb-ear/practica1-ejb-ejb-1.0-    SNAPSHOT/SaludaEJB!com.certificatic.practica1.ejb.SaludaEJB, java:global/practica1-ejb-ear/practica1-ejb-ejb-    1.0-SNAPSHOT/SaludaEJB!com.certificatic.practica1.ejb.local.SaludaEJBLocal]
    2015-03-08T22:06:27.866-0600|Información: Inicializando Mojarra 2.1.6 (SNAPSHOT 20111206) para el contexto   '/practica1-ejb'
    2015-03-08T22:06:28.272-0600|Información: WEB0671: Loading application [practica1-ejb-ear#practica1-ejb- web-1.0-SNAPSHOT.war] at [/practica1-ejb]
    2015-03-08T22:06:28.518-0600|Información: practica1-ejb-ear was successfully deployed in 1,908 milliseconds.


Eliminamos todos los archivos de webapp del modulo web

![](http://snag.gy/u2EED.jpg)

Creamos un index.jsp con el _wizard_ de eclipse

index.jsp:

```jsp
    <%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
    <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
    <html>
    <head>
    <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
    <title>Insert title here</title>
    </head>
    <body>
	<form action="SaludaServlet">
	Cual es tu nombre?	<input maxlength="50" name="nombre" size="50"> 
	<input name="Saludame" type="submit">
	</form>
    </body>
    </html>
```
Creamos un salida.jsp con el wizard de eclipse

```html
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
</head>
<body>


<h2>${requestScope.saludoHola}! </h2>
</body>
</html>
```

Creamos ahora un _servlet_ llamado _SaludaServlet_:

![](http://snag.gy/91S37.jpg)

###Inyección por anotación

Con el siguiente código que muestra:

```java
package com.certificatic.servlet;

import java.io.IOException;

import javax.ejb.EJB;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.certificatic.practica1.ejb.SaludaEJB;

/**
 * Servlet implementation class SaludaServlet
 */
@WebServlet("/SaludaServlet")
public class SaludaServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;
	
	@EJB
	SaludaEJB saludaEJB; 
       
 

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		String saludo=request.getParameter("nombre");
		request.setAttribute("saludoHola", "Hola "+saludo+"!!");
		request.getRequestDispatcher("salida.jsp").forward(request, response);
	}


}
```

Abrimos un _browser_ con la dirección http://localhost:8080/practica-ejb/

![](http://snag.gy/6laLP.jpg)


Saludame

![](http://snag.gy/hE4Iu.jpg) 

###Acceso Remoto

Ahora vamos a realizar un llamado remoto al **Saludaejb**

Creamos un nuevo proyecto maven con el _wizard_ de eclipse

![](http://snag.gy/zEXQQ.jpg)


Usamos el _wizard_ para cargar los arquetipos de maven central y seleccionamos el java 1.6 (notese la primer diferencia con respecto al proyecto ejb-practica que acabamos de probar)

![](http://snag.gy/zrofR.jpg)


Las nuevas coordenadas de este proyecto serán:


![](http://snag.gy/x9SLf.jpg)

ahora creamos una clase **RemoteTest.java** con el siguiente código:

```java
package certificatic.business.pratica.remote;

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


_**Fin...**_