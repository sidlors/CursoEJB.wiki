###Probar Time Services

Generamos nuestro arquetipo 
```
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 2
Define value for property 'groupId': : mx.certificatic.practicas
Define value for property 'artifactId': : practica7
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.practicas: :
Confirm properties configuration:
groupId: mx.certificatic.practicas
artifactId: practica7
version: 1.0-SNAPSHOT
package: mx.certificatic.practicas
 Y: :
```

E importamos a Eclipse


2) Vamos a crear las siguientes clases en cada modulo (Recuerda que en eclipse solo copias y pegas)

###Modulo jee-ejb

**EjbTimerSessionBean.java**

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.timers.beans;

import java.util.Date;
import javax.ejb.Remote;
import javax.ejb.Stateless;
import javax.ejb.LocalBean;
import javax.ejb.Schedule;
import javax.ejb.Timer;
import mx.certificatic.practicas.api.timers.EjbTimerSessionBeanRemote;

/**
 *
 * @author jhernandez
 */
@Stateless
@LocalBean
@Remote(EjbTimerSessionBeanRemote.class)
public class EjbTimerSessionBean implements EjbTimerSessionBeanRemote {
    int contador;

    // Add business logic below. (Right-click in editor and choose
    // "Insert Code > Add Business Method")
    
    //persistent significa que toda tarea que no se ejecuto se encolaria e iniciaria su proceso
    //en cuanto el ejb se recupere (default: false)
    /* (non-Javadoc)
	 * @see com.timers.EjbTimerSessionBeanRemote#tareaProgramada(javax.ejb.Timer)
	 */
    @Override
	@Schedule (persistent=false, minute="*", second="0/5", hour="*")
    public void tareaProgramada(Timer timer){
        
        if (contador < 20){
            System.out.println("Tarea ejecutada: " + (contador++)  + " "+new Date());
        }else{
            timer.cancel();
            System.out.println("Tarea cancelada: "+contador);
        }
    }
}

```

**SessionBeanTimeOut.java**

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package mx.certificatic.practicas.timers.beans;

import java.util.Date;

import javax.annotation.Resource;
import javax.ejb.Remote;
import javax.ejb.Stateless;
import javax.ejb.LocalBean;
import javax.ejb.TimedObject;
import javax.ejb.Timeout;
import javax.ejb.Timer;
import javax.ejb.TimerService;

import mx.certificatic.practicas.api.timers.SessionBeanTimeOutRemote;

/**
 *
 * @author jhernandez
 */
@Stateless
@LocalBean
@Remote(SessionBeanTimeOutRemote.class)
public class SessionBeanTimeOut /*implements TimedObject*/ implements SessionBeanTimeOutRemote {

    int contador;
    @Resource
    private TimerService mTimerSErvice;
    // es lo mismo que anotar: 
    //@Timeout
    /*@Override
     public void ejbTimeout(Timer timer) {
        
     }*/

    /* (non-Javadoc)
	 * @see com.timers.SessionBeanTimeOutRemote#iniciarTimer()
	 */
    @Override
	public void iniciarTimer() {
        
            // este metodo es mas flexible con respecto al schedule puesto que es parametrizable
            // su tiempo de ejecucion y repeticion
           Timer timer=mTimerSErvice.createIntervalTimer(5000, 5000, null);
    }

    /* (non-Javadoc)
	 * @see com.timers.SessionBeanTimeOutRemote#tareaProgramadaTimeOut(javax.ejb.Timer)
	 */
    @Override
	@Timeout
    public void tareaProgramadaTimeOut(Timer timer) {

        if (contador < 20) {
            System.out.println("@Timeout :Tarea ejecutada: " + (contador++) + " " + new Date());
        } else {
            timer.cancel();
            System.out.println("@Timeout: Tarea cancelada: " + contador);
        }
    }
}
```
###Modulo jee-ejb-api


**EjbTimerSessionBeanRemote.java**
```java

package mx.certificatic.practicas.api.timers;
import javax.ejb.Timer;

public interface EjbTimerSessionBeanRemote {

	//persistent significa que toda tarea que no se ejecuto se encolaria e iniciaria su proceso
	//en cuanto el ejb se recupere (default: false)
	public abstract void tareaProgramada(Timer timer);

}
```

**SessionBeanTimeOutRemote.java**
```java
package mx.certificatic.practicas.api.timers;
import javax.ejb.Timer;

public interface EjbTimerSessionBeanRemote {

	//persistent significa que toda tarea que no se ejecuto se encolaria e iniciaria su proceso
	//en cuanto el ejb se recupere (default: false)
	public abstract void tareaProgramada(Timer timer);

}
```

###Modulo jee-war

**ServletTimer .java**

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.timers.servlet;


import java.io.IOException;
import java.io.PrintWriter;

import javax.ejb.EJB;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import mx.certificatic.practicas.timers.beans.SessionBeanTimeOut;

/**
 *
 * @author jhernandez
 */
@WebServlet(name = "ServletTimer", urlPatterns = {"/ServletTimer"})
public class ServletTimer extends HttpServlet {
    @EJB
    SessionBeanTimeOut ejb;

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
        
        ejb.iniciarTimer();
        
        try (PrintWriter out = response.getWriter()) {
            /* TODO output your page here. You may use following sample code. */
            out.println("<!DOCTYPE html>");
            out.println("<html>");
            out.println("<head>");
            out.println("<title>Servlet ServletTimer</title>");            
            out.println("</head>");
            out.println("<body>");
            out.println("<h1>Servlet ServletTimer at " + request.getContextPath() + "</h1>");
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

![](http://snag.gy/u8FON.jpg)

4) Haz el deploy  y Analiza el log de la salida:


5) Ahora y tira la siguiente url 

[localhost:8080/web/ServletTimer](localhost:8080/web/ServletTimer) 

De dispara el timer programado


Cual es la conclusion??