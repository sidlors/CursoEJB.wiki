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

##Creación del proyecto a partir de un arquetipo

Corremos en linea de comandos (les recomiendo [emu64](http://sourceforge.net/projects/conemu/)) la siguiente instrucción:

     cd %USER_HOME%\git
     mvn archetype:generate -Dfilter=de.akquinet.jbosscc:jbosscc-javaee6-modular-ear-archetype 

Nos preguntara que arquetipo queremos, le damos 1

    Choose archetype:
    1: remote -> de.akquinet.jbosscc:jbosscc-javaee6-modular-ear-archetype (Maven Archetype to generate a modular Java EE 6 based project skeleton.)

Vamos a dar las coordenadas de nuestro proyecto

    Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 1
    Define value for property 'groupId': : com.certificatic.practicas
    Define value for property 'artifactId': : practica-ejb
    Define value for property 'version':  1.0-SNAPSHOT: :
    Define value for property 'package':  com.certificatic.practicas: :
    Confirm properties configuration:
    groupId: com.certificatic.practicas
    artifactId: practica1-ejb
    version: 1.0-SNAPSHOT
    package: com.certificatic.practicas
    Y: :

Nos generara un proyecto jee :)

````
├───practica-ejb-bootstrap
│   └───src
│       └───main
│           ├───java
│           │   └───com
│           │       └───certificatic
│           │           └───practicas
│           └───resources
│               └───META-INF
├───practica-ejb-ear
├───practica-ejb-ejb
│   └───src
│       ├───main
│       │   ├───java
│       │   │   └───com
│       │   │       └───certificatic
│       │   │           └───practicas
│       │   │               ├───dao
│       │   │               │   └───common
│       │   │               └───logging
│       │   └───resources
│       │       └───META-INF
│       └───test
│           └───java
│               └───com
│                   └───certificatic
│                       └───practicas
│                           └───dao
├───practica-ejb-jpa
│   └───src
│       ├───main
│       │   ├───java
│       │   │   └───com
│       │   │       └───certificatic
│       │   │           └───practicas
│       │   │               └───common
│       │   └───resources
│       │       └───META-INF
│       └───test
│           ├───java
│           │   └───com
│           │       └───certificatic
│           │           └───practicas
│           │               └───testdata
│           └───resources
│               └───META-INF
└───practica-ejb-web
    └───src
        ├───main
        │   ├───java
        │   │   └───com
        │   │       └───certificatic
        │   │           └───practicas
        │   │               ├───annotation
        │   │               └───security
        │   └───webapp
        │       ├───resources
        │       │   ├───css
        │       │   └───images
        │       └───WEB-INF
        │           └───templates
        └───test
            └───java
                └───com
                    └───certificatic
                        └───practicas
                            ├───injectionprovider
                            └───security
````


##Importación del Arquetipo a eclipse

Abrimos eclipse, damos en file -> import... 

![import](http://snag.gy/4GWlw.jpg)

Localizamos el proyecto que en el paso anterior creamos con línea de comandos

![finally](http://snag.gy/8uWhZ.jpg)

Vamos a eliminar el modulo JPA Y Bootstrap ya que por el momento no lo vamos a utilizar

![](http://snag.gy/gTKe3.jpg)

Ahora eliminamos todos los packages ya que algunas dependencias ya no existen, adicional damos un ajuste de las dependencias que ya no existen jpa y bootstrap

Añadimos una dependencia muy importante

![](http://snag.gy/yepd5.jpg)

de tal forma que nuestro pom padre quedara:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
    <artifactId>ejb-hola-mundo</artifactId>
    <groupId>certificatic.business.pratica</groupId>
    <version>0.0.1-SNAPSHOT</version>
  </parent>
	<groupId>com.certificatic.practicas</groupId>
	<artifactId>practica-ejb</artifactId>
	<version>1.0-SNAPSHOT</version>
	<packaging>pom</packaging>
	<name>practica-ejb Parent</name>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<javaee6.web.spec.version>2.0.0.Final</javaee6.web.spec.version>

	</properties>

	<dependencyManagement>
		<dependencies>

	
			<dependency>
				<groupId>com.certificatic.practicas</groupId>
				<artifactId>practica-ejb-ejb</artifactId>
				<version>1.0-SNAPSHOT</version>
				<type>ejb</type>
			</dependency>

			<dependency>
				<groupId>com.certificatic.practicas</groupId>
				<artifactId>practica-ejb-bootstrap</artifactId>
				<version>1.0-SNAPSHOT</version>
				<type>ejb</type>
			</dependency>

			<dependency>
				<groupId>com.certificatic.practicas</groupId>
				<artifactId>practica-ejb-web</artifactId>
				<version>1.0-SNAPSHOT</version>
				<type>war</type>
				<scope>compile</scope>
			</dependency>

			<dependency>
				<groupId>org.jboss.spec</groupId>
				<artifactId>jboss-javaee-web-6.0</artifactId>
				<version>${javaee6.web.spec.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>

			<dependency>
				<groupId>org.jboss.spec.javax.servlet</groupId>
				<artifactId>jboss-servlet-api_3.0_spec</artifactId>
				<version>1.0.0.Final</version>
				<scope>provided</scope>
			</dependency>

			<dependency>
				<groupId>javax.faces</groupId>
				<artifactId>jsf-api</artifactId>
				<version>2.0</version>
				<scope>provided</scope>
			</dependency>

		</dependencies>
	</dependencyManagement>


	<dependencies>
		<!-- Test dependencies -->
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.10</version>
			<scope>test</scope>
		</dependency>



		<dependency>
			<groupId>de.akquinet.jbosscc</groupId>
			<artifactId>jbosscc-needle</artifactId>
			<version>2.1</version>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>org.slf4j</groupId>
			<artifactId>slf4j-simple</artifactId>
			<version>1.6.4</version>
			<scope>test</scope>
		</dependency>
		
		<dependency>
			<groupId>javax</groupId>
			<artifactId>javaee-api</artifactId>
			<version>6.0</version>
		</dependency>


	</dependencies>

	<build>
		<pluginManagement>
			<plugins>
				<plugin>
					<artifactId>maven-compiler-plugin</artifactId>
					<version>2.3.2</version>
					<configuration>
						<source>1.6</source>
						<target>1.6</target>
					</configuration>
				</plugin>

				<plugin>
					<artifactId>maven-jar-plugin</artifactId>
					<version>2.4</version>
					<executions>
						<execution>
							<goals>
								<goal>test-jar</goal>
							</goals>
						</execution>
					</executions>
					<configuration>
						<archive>
							<manifest>
								<addClasspath>true</addClasspath>
							</manifest>
						</archive>
					</configuration>
				</plugin>

				<plugin>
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

				<plugin>
					<groupId>org.jboss.as.plugins</groupId>
					<artifactId>jboss-as-maven-plugin</artifactId>
					<version>7.1.0.Beta1b</version>
					<inherited>true</inherited>
					<configuration>
						<skip>true</skip>
					</configuration>
				</plugin>

				<plugin>
					<groupId>org.bsc.maven</groupId>
					<artifactId>maven-processor-plugin</artifactId>
					<version>2.0.5</version>
				</plugin>

				<plugin>
					<groupId>org.codehaus.mojo</groupId>
					<artifactId>build-helper-maven-plugin</artifactId>
					<version>1.7</version>
				</plugin>
			</plugins>
		</pluginManagement>
	</build>

  <modules>
    <module>practica-ejb-ejb</module>
    <module>practica-ejb-web</module>
    <module>practica-ejb-ear</module>
  </modules>
</project>
```

Finalmente mapeamos una carpeta muy importante del ear dando click derecho sobre el y damos la opcion add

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