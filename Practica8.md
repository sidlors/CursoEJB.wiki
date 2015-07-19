###Probar Interceptores

Generamos nuestro arquetipo 
```
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 2
Define value for property 'groupId': : mx.certificatic.practicas
Define value for property 'artifactId': : practica8
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.practicas: :
Confirm properties configuration:
groupId: mx.certificatic.practicas
artifactId: practica8
version: 1.0-SNAPSHOT
package: mx.certificatic.practicas
 Y: :
```

E importamos a Eclipse


2) Vamos a crear las siguientes clases en cada modulo (Recuerda que en eclipse solo copias y pegas)

###Modulo jee-ejb

**LocalEJB.java**

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.interceptores.ejb;

import javax.ejb.Stateless;
import javax.interceptor.Interceptors;

import mx.certificatic.practicas.interceptores.Inter;

/**
 *
 * @author jhernandez
 */
@Stateless
@Interceptors(Inter.class)
public class LocalEJB {

	public String metodo(String cadena) {
		System.out.println("Método");
		cadena = cadena + " Hola desde el EJB";

		return cadena;
	}

	/*
	 * Tambie es posible definir asi el interceptor y quitando la anotacion
	 * 
	 * @AroundInvoke public Object aop(InvocationContext invocationContext){
	 * Object obj=null; Object[] params= invocationContext.getParameters();
	 * 
	 * for (Object x: params){ System.out.println("Parametro :\'" +
	 * (String)x+"\'"); } System.out.println("Start metodo : \'" +
	 * invocationContext.getMethod()+"\'" );
	 * params[0]=" Analizado en Interceptor (Inter.class) "; try {
	 * invocationContext.setParameters(params); obj=invocationContext.proceed();
	 * System.out.println("obj: "+obj); } catch (Exception e) { obj="interex"; }
	 * obj=obj+" inter "; System.out.println("End"); return obj; }
	 */

}

```

**Inter.java**

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.interceptores;

import javax.interceptor.AroundInvoke;
import javax.interceptor.InvocationContext;

/**
 *
 * @author jhernandez
 */
public class Inter {
    @AroundInvoke
    public Object aop(InvocationContext invocationContext){
        Object obj=null;
        Object[] params= invocationContext.getParameters();
        
        for (Object x: params){
            System.out.println("Parametro :\'" + (String)x+"\'");
        }
        System.out.println("Start metodo : \'" + invocationContext.getMethod()+"\'" );
        params[0]=" Analizado en Interceptor (Inter.class) ";
        try {
            invocationContext.setParameters(params);
            obj=invocationContext.proceed();
            System.out.println("obj: "+obj);
        } catch (Exception e) {
            obj="interex";
        }
        obj=obj+" inter ";
        System.out.println("End");
        return obj;
    }
}

```


###Modulo jee-war

****

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.interceptores.servlets;


import java.io.IOException;
import java.io.PrintWriter;

import javax.ejb.EJB;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import mx.certificatic.practicas.interceptores.ejb.LocalEJB;

/**
 *
 * @author jhernandez
 */
@WebServlet(name = "ServletInterceptor", urlPatterns = {"/ServletInterceptor"})
public class ServletInterceptor extends HttpServlet {
    
    @EJB
    LocalEJB ejb;
    

    /**
     * Processes requests for both HTTP <code>GET</code> and <code>POST</code>
     * methods.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    protected void processRequest(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        
        String regreso=ejb.metodo("Hola desde el servlet");
        System.out.println("Regreso en el servlet: \'"+ regreso+"\'");
        try (PrintWriter out = response.getWriter()) {
            /* TODO output your page here. You may use following sample code. */
            out.println("<!DOCTYPE html>");
            out.println("<html>");
            out.println("<head>");
            out.println("<title>Servlet ServletInterceptor</title>");            
            out.println("</head>");
            out.println("<body>");
            out.println("<h1>Servlet ServletInterceptor at " + request.getContextPath() + "</h1>");
            out.println("</body>");
            out.println("</html>");
        }
    }

    // <editor-fold defaultstate="collapsed" desc="HttpServlet methods. Click on the + sign on the left to edit the code.">
    /**
     * Handles the HTTP <code>GET</code> method.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        processRequest(request, response);
    }

    /**
     * Handles the HTTP <code>POST</code> method.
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

3) Construye tu proyecto

![](http://snag.gy/ter1P.jpg)

4) Haz el deploy  y Analiza el log de la salida:


5) Ahora y tira la siguiente url 

[http://localhost:8080/web/ServletInterceptor](http://localhost:8080/web/ServletInterceptor) 

Con lo cual se dispara el interceptor del ejb

```
|Parametro :'Hola desde el servlet'|#]

|Start metodo : 'public java.lang.String mx.certificatic.practicas.interceptores.ejb.LocalEJB.metodo(java.lang.String)'|#]

|Método|#]|obj:  Analizado en Interceptor (Inter.class)  Hola desde el EJB|#]
|End|#]

|Regreso en el servlet: ' Analizado en Interceptor (Inter.class)  Hola desde el EJB inter '|#]

```

Lista la auditoria!