Practica 9

Generamos nuestro proyecto del arquetipo
>mvn archetype:generate -DarchetypeCatalog=local

```
2: local -> mx.certificatic.practicas:archetype-certificatic-final-archetype (archetype-certificatic-final-archetype)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 2
Define value for property 'groupId': : mx.certificatic.practicas
Define value for property 'artifactId': : practica-9
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.practicas: :
Confirm properties configuration:
groupId: mx.certificatic.practicas
artifactId: practica-9
version: 1.0-SNAPSHOT
package: mx.certificatic.practicas
 Y: :
```
Ahora lo importamos a Eclipse

![](http://snag.gy/AbJDM.jpg)



* Configurar usuario y roles en glassFish

Ahora configuramos el servidor

![](http://snag.gy/eorn5.jpg)

Damos nuevo, nombre admin, password admin,  

![](http://snag.gy/uPmg6.jpg)


* Generar EJB con los siguientes roles @RolesAllowed ({"oro", "plata", "bronce"})
* Agregar método public String saludo(String saludo){}

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.seguridad.ejb;

import java.security.Principal;
import javax.annotation.Resource;
import javax.annotation.security.RolesAllowed;
import javax.ejb.Stateless;
import javax.ejb.LocalBean;
import javax.ejb.SessionContext;

/**
 *
 * @author sanborn
 */
@Stateless
@LocalBean
@RolesAllowed({"oro","plata","bronce"})
public class SessionBeanSeguridad {

    @Resource
    protected SessionContext sc;
    
    public String Saludo(){
        System.out.println("");
        //seguridad programatica
        Principal principal=sc.getCallerPrincipal();
        System.out.println("El rol que me llamo fue: "+principal.getName());
        try{
                System.out.println(sc.isCallerInRole("bronce"));
                System.out.println(sc.isCallerInRole("plata"));
                System.out.println(sc.isCallerInRole("oro"));
        }catch(Exception e){
        }
        return "Hola soy ejb metodo Saludo llamado por: "+principal.getName();
    }
    // Add business logic below. (Right-click in editor and choose
    // "Insert Code > Add Business Method")
}
```


 Crear servlet declarar roles:
![](http://snag.gy/MndMI.jpg)
```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.seguridad.servlet;

import java.io.IOException;
import java.io.PrintWriter;

import javax.ejb.EJB;
import javax.servlet.ServletException;
import javax.servlet.annotation.HttpMethodConstraint;
import javax.servlet.annotation.ServletSecurity;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import mx.certificatic.practicas.seguridad.ejb.SessionBeanSeguridad;


/**
 *
 * @author sanborn
 */
@WebServlet(name = "SeguridadServlet", urlPatterns = {"/SeguridadServlet"})
@ServletSecurity(
        httpMethodConstraints = {
                @HttpMethodConstraint(value = "GET",rolesAllowed = {"oro","plata"})
        }
)
public class SeguridadServlet extends HttpServlet {
    
    @EJB
    SessionBeanSeguridad ejb;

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
        
        
        try (PrintWriter out = response.getWriter()) {
            /* TODO output your page here. You may use following sample code. */
            out.println("<!DOCTYPE html>");
            out.println("<html>");
            out.println("<head>");
            out.println("<title>Servlet SeguridadServlet</title>");            
            out.println("</head>");
            out.println("<body>");
           // out.println("<h1> " + cadena + "</h1>");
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
        
        String cadena=ejb.Saludo();
        
          response.setContentType("text/html;charset=UTF-8");
        
        
        try (PrintWriter out = response.getWriter()) {
            /* TODO output your page here. You may use following sample code. */
            out.println("<!DOCTYPE html>");
            out.println("<html>");
            out.println("<head>");
            out.println("<title>Servlet SeguridadServlet</title>");            
            out.println("</head>");
            out.println("<body>");
            out.println("<h1> " + cadena + "</h1>");
            out.println("</body>");
            out.println("</html>");
        }
        
//processRequest(request, response);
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

* Configurar roles en glassfish-web.xml 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE glassfish-web-app PUBLIC "-//GlassFish.org//DTD GlassFish Application Server 3.1 Servlet 3.0//EN" "http://glassfish.org/dtds/glassfish-web-app_3_0-1.dtd">
<glassfish-web-app error-url="">
  <security-role-mapping>
    <role-name>oro</role-name>
    <principal-name>admin</principal-name>
  </security-role-mapping>
  <class-loader delegate="true"/>
  <jsp-config>
    <property name="keepgenerated" value="true">
      <description>Keep a copy of the generated servlet class' java code.</description>
    </property>
  </jsp-config>
</glassfish-web-app>

```

* Accesar al servlet por el método GET

[http://localhost:8080/web/SeguridadServlet](http://localhost:8080/web/SeguridadServlet)
* Jugar con @DeclareRoles y @RolesAllowed  



##Parte 2

quitando la seguridad en el servlet y generar un nuevo EJB ¿Si se comenta la anotación @RunAs del primer ejb, nos 
permite ejecutar el método del segundo ejb?

![](http://snag.gy/Ae4uO.jpg)

Vamos a crear otro servlet:

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.seguridad.servlet;

import java.io.IOException;
import java.io.PrintWriter;

import javax.ejb.EJB;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import mx.certificatic.practicas.seguridad.ejb.SessionBeanRunAs;

/**
 *
 * @author sanborn
 */
@WebServlet(name = "SeguridadServletRunAs", urlPatterns = {"/SeguridadServletRunAs"})
public class SeguridadServletRunAs extends HttpServlet {
    @EJB
    SessionBeanRunAs ejbRunAs;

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
        try (PrintWriter out = response.getWriter()) {
            /* TODO output your page here. You may use following sample code. */
            out.println("<!DOCTYPE html>");
            out.println("<html>");
            out.println("<head>");
            out.println("<title>Servlet SeguridadServletRunAs</title>");            
            out.println("</head>");
            out.println("<body>");
            out.println("<h1>Servlet SeguridadServletRunAs at " + request.getContextPath()+ "</h1>");
            out.println("<h3>"+ejbRunAs.Saludo()+"</h3>");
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

Y creamos un nuevo Bean SessionBeanRunAs que invoca al metodo

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package mx.certificatic.practicas.seguridad.ejb;

import java.security.Principal;
import javax.annotation.Resource;
import javax.annotation.security.RunAs;
import javax.ejb.EJB;
import javax.ejb.Stateless;
import javax.ejb.LocalBean;
import javax.ejb.SessionContext;

/**
 *
 * @author sanborn
 */
@Stateless
@LocalBean
@RunAs("oro")
public class SessionBeanRunAs {
    @EJB
    SessionBeanSeguridad ejbSeguridad;
    @Resource
    protected SessionContext sc;

    public String Saludo(){
     Principal principal=sc.getCallerPrincipal();
        System.out.println("El rol que me llamo fue: "+principal.getName());
        try{
                System.out.println(sc.isCallerInRole("bronce"));
                System.out.println(sc.isCallerInRole("plata"));
                System.out.println(sc.isCallerInRole("oro"));
        }catch(Exception e){
        }
        //return "Hola soy ejb metodo Saludo llamado por: "+principal.getName();
       return ejbSeguridad.Saludo();
    }
}

```

##Parte3

* Agregar otro usuario en la consola de GlassFish
* Probar los métodos getCallerPrincipal y isCallerInRole

