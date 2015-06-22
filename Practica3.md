###Practica 3

1.- Para esta practica vamos a agregar un modulo maven al proyecto con la finalidad de guardar en ellas las interfaces damos click derecho sobre nuestro proyecto

![](http://snag.gy/xqXit.jpg)

Luego buscamos Maven Module

![](http://snag.gy/MJ2ln.jpg)

New Maven Module (Darle palomita en _create a simple project_) con el nombre:
###jee-ejb-api

![](http://snag.gy/hhrH8.jpg)

Damos finish

Y en el recién creado modulo creamos la clase _Person_


2.- Vamos a agregar este modulo como dependencia al modulo ###jee-ejb

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<artifactId>practica3-ear</artifactId>
		<groupId>mx.certificatic.curso.ejb.practicas</groupId>
		<version>1.0-SNAPSHOT</version>
	</parent>

	<artifactId>jee-ejb</artifactId>
	<packaging>ejb</packaging>


	<dependencies>
		<dependency>
			<groupId>mx.certificatic.curso.ejb.practicas</groupId>
			<artifactId>jee-ejb-api</artifactId>
			<version>1.0-SNAPSHOT</version>
		</dependency>
	</dependencies>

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

3.- **En el módulo jee-ejb**  Crearemos una clase llamada PersonEJB

```java
package mx.certificatic.ejb.practica3.service;

import javax.annotation.PostConstruct;
import javax.annotation.PreDestroy;
import javax.ejb.Local;
import javax.ejb.LocalBean;
import javax.ejb.Remote;
import javax.ejb.Stateless;

import mx.certificatic.ejb.practica3.model.Person;

/**
 * Session Bean implementation class PersonEJB
 */
@Stateless
@LocalBean
@Remote(PersonEJBRemote.class)
@Local(PersonEJBLocal.class)
public class PersonEJB{
	
	@PostConstruct
	private void init(){
		System.out.println("Se inicia PersonEJB" );
	}
	


	public void addPerson(Person person) {
		
		person.setId(2);
		System.out.println(person.getId());
		
	}

	@PreDestroy
	private void clean(){
		System.out.println("se termino..." );
	}

}

```
Vamos a tener unos errores, que vammos a corregir con lo siguiente


4.- Creamos en el modulo **jee.ejb.api** las interfaces _PersonEJBLocal.java_ y _PersonEJBRemote.java_

PersonEJBLocal.java

```java

package mx.certificatic.ejb.practica3.service;

public interface PersonEJBLocal {

}

```

PersonEJBRemote.java

```java
package mx.certificatic.ejb.practica3.service;
import mx.certificatic.ejb.practica3.model.Person;

public interface PersonEJBRemote {
	
	void addPerson(Person person);
}
```

5.- Creamos luego la Clase de Modelo Person.java:

```java
package mx.certificatic.ejb.practica3.model;
import java.io.Serializable;
import java.util.Date;

public class Person implements Serializable{
    private int id;
    private String name;
    private Date bdate;
    private Character gender;
    
    

    public Person() {
		super();
	}

	public Person(int id, String name, Date bdate, Character gender) {
        super();
        this.id = id;
        this.name = name;
        this.bdate = bdate;
        this.gender = gender;
    }

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public Date getBdate() {
		return bdate;
	}

	public void setBdate(Date bdate) {
		this.bdate = bdate;
	}

	public Character getGender() {
		return gender;
	}

	public void setGender(Character gender) {
		this.gender = gender;
	}

    //Getters and Setters
}
```

6.- Limpiamos, Compilamos e instalamos con Maven:

$) mvn clean compile install 

ó

![](http://snag.gy/lq6ms.jpg)

Y lo __deployamos__, ya sea por consola (http://localhost:4848)


7.- Si todo funciono correctamente vamos a crear un cliente de esta arquitectura definida y desarrollada.

Vamos a crear un proyecto maven nuevo

![](http://snag.gy/UThuR.jpg)

create a simple maven project

![](http://snag.gy/jIWhI.jpg)

groupId: mx.certificatic.curso.ejb.practicas
ArtefactId: practica3-client
version: 0.0.1-SNAPSHOT
package: jar

![](http://snag.gy/PiWYR.jpg)

Vamos a dar clic derecho sobre el proyecto maven recién creado y en propiedades...  nos vamos a la siguiente pantalla:

![](http://snag.gy/M1oZN.jpg)

Ahi damos clic sobre el boton _Add External Jars..._ buscamos la libreria gf-client que se encuantra en C:\glassfish3\glassfish\lib


En el pom del proyecto colocamos lo siguiente:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>mx.certificatic.curso.ejb.practicas</groupId>
	<artifactId>practica3-client</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<dependencies>
		<dependency>
			<groupId>mx.certificatic.curso.ejb.practicas</groupId>
			<artifactId>jee-ejb-api</artifactId>
			<version>1.0-SNAPSHOT</version>
		</dependency>
	</dependencies>
	<build>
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
	</build>
</project>
```

Nota que agregamos la dependencia del jee-ejb-api que ya esta en nuestro repositorio maven local

8.- Creamos la clase que sera el cliente de nuestro servicio

```java
package mx.com.certificatic.practica3.client;

import java.util.ArrayList;
import java.util.List;
import java.util.Properties;

import javax.naming.InitialContext;
import javax.naming.NamingException;

import mx.certificatic.ejb.practica3.model.Person;
import mx.certificatic.ejb.practica3.service.PersonEJBRemote;

public class App {


	public static void main(String[] args) {
		Properties prop = new Properties();
        InitialContext ctx= null;
        List<Double>datos=new ArrayList<Double>();
        prop.put("org.omg.CORBA.ORBInitialHost","localhost");
        prop.put("org.omg.CORBA.ORBInitialPort","3700");
        prop.put("java.naming.factory.initial","com.sun.enterprise.naming.SerialInitContextFactory");
        prop.put("java.naming.factory.url.pkgs","com.sun.enterprise.naming");
        prop.put("java.naming.factory.state","com.sun.corba.ee.impl.presentation.rmi.JNDIStateFactoryImpl");
        try {
            ctx = new InitialContext(prop);
            PersonEJBRemote personEjb=(PersonEJBRemote)ctx.lookup("java:global/jee-ear-1.0-SNAPSHOT/jee-ejb-1.0-SNAPSHOT/PersonEJB!mx.certificatic.ejb.practica3.service.PersonEJBRemote");
            Person persona=new Person();
            persona.setId(1);
           personEjb.addPerson(persona);
           System.out.println(persona.getId());
        } catch (NamingException e) {
            System.err.println(e.getMessage());
        }
	}

}

```


9.- Finalmente corremos este archivo y validamos que los mensajes del ejb invocado esten siendo pintados en la consola de glassfish de manera correcta.
________________________________________________________________________________

###Llamadas Asincronas a un ejb

1) Vamos a crear un ejb con llamadas asíncronas

```java

import java.io.*;
import java.util.Date;
import java.util.concurrent.Future;
import javax.ejb.AsyncResult;
import javax.ejb.Asynchronous;
import javax.servlet.*;
import javax.servlet.http.*;
import javax.ejb.EJB;
import javax.ejb.Stateless;
import javax.servlet.annotation.WebServlet;


@Stateless
@Asynchronous
public class CalculatorBean {

    public Future<Integer> asyncAdd(StringBuilder sb, int num1, int num2) {

        sb.append("start running asyncAdd in thread " + Thread.currentThread().getName() + "<br/>");
        try {

            Thread.sleep(1000);
        } catch (InterruptedException e) {
            System.out.println("Error occured while trying to make this thread asleep.");
            e.printStackTrace();
        }
        int result = num1 + num2;
        sb.append("Addition calculation is finished: " + new Date() + "<br/>");
        sb.append("Finished running asyncAdd in thread " + Thread.currentThread().getName() + "<br/>");
        return new AsyncResult<Integer>(result);
    }

    public Future<Integer> asyncSubtract(StringBuilder sb, int num1, int num2) {

        sb.append("Start running asyncSubtract in thread " + Thread.currentThread().getName() + "<br/>");
       try {

// sleep to pretend this calculation needs some time to finish
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            System.out.println("Error occured while trying to make this thread asleep.");
            e.printStackTrace();
        }
        int result = num1 - num2;
        sb.append("Subtraction calculation is finished: " + new Date() + "<br/>");
        sb.append("Finished running asyncSubtract in thread " + Thread.currentThread().getName() + "<br/>");
        return new AsyncResult<Integer>(result);

    }
}


```

2) Ahora un servlet que mande a llamar a este servicio

```java

import java.io.IOException;
import java.io.PrintWriter;
import java.util.Date;
import java.util.concurrent.Future;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.ejb.EJB;


@WebServlet(name = "CalcInvokeServlet", urlPatterns = {"/CalcInvokeServlet"})
public class CalcInvokeServlet extends HttpServlet {
    @EJB
CalculatorBean calcBean;

    /**
     * Processes requests for both HTTP
     * <code>GET</code> and
     * <code>POST</code> methods.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    protected void processRequest(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        try {
            /*
             * TODO output your page here. You may use following sample code.
             */
            out.println("<html>");
            out.println("<head>");
            out.println("<title>Servlet CalcInvokeServlet</title>");            
            out.println("</head>");
            out.println("<body>");
            out.println("<h1>Servlet CalcInvokeServlet at " + request.getContextPath() + "</h1>");
            out.println("</body>");
            out.println("</html>");
        } finally {            
            out.close();
        }
    }

    // <editor-fold defaultstate="collapsed" desc="HttpServlet methods. Click on the + sign on the left to edit the code.">
    /**
     * Handles the HTTP
     * <code>GET</code> method.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        StringBuilder sb = new StringBuilder();

        sb.append("Begin addition calculation: " + new Date() + "<br/>");
        Future<Integer> addFuture = calcBean.asyncAdd(sb, 1, 1); 
        
        sb.append("Begin subtraction calculation: " + new Date() + "<br/>");
    Future<Integer> subtractFuture = calcBean.asyncSubtract(sb, 2, 1); 
    
    sb.append("Do some other work and wait for results from " + "asynchronous calculations." + "<br/>");
     while (!addFuture.isDone() || !subtractFuture.isDone()) {
     try {
      Thread.sleep(100);

     } catch (InterruptedException e) {
      System.out.println("Error occured while trying to make this thread asleep.");
      e.printStackTrace();
      return;
       }
     }
     request.setAttribute("message", sb.toString());
    request.getRequestDispatcher("response.jsp").forward(request, response);
     

       }


    /**
     * Handles the HTTP
     * <code>POST</code> method.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        processRequest(request, response);
    }

    /**
     * Returns a short description of the servlet.
     *
     * @return a String containing servlet description
     */
    @Override
    public String getServletInfo() {
        return "Short description";
    }// </editor-fold>
}


```

3) Deployamos en glassfish y probamos