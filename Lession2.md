# Arquitectura de Java EE 6

##Objetivos

* [Historia de JAVA EE](#historia)
* [Definir la arquitectura de JAVA EE 6](#arquitectura)



###Historia

![hist](http://snag.gy/hHK2C.jpg)

###Arquitectura 

![arq](http://snag.gy/9bbNh.jpg)

### [Las Especificaciones EE 6](https://jcp.org/en/home/index)

| Área de la Tecnología  | Nombre de la Especificación  | JRS  |
|---|---|---|
|**Web Services**| JAX-RS: The JavaTM API for RESTful Web Services  | [JRS 311](https://jcp.org/en/jsr/detail?id=311) |
|   | Contexts and Dependency Injection for the Java  |  [JRS 299](https://jcp.org/en/jsr/detail?id=299) |
|   | Implementing Enterprise Web Services  |  [JRS 109](https://jcp.org/en/jsr/detail?id=109) |
|   | Java API for XML-Based Web Services (JAX-WS) 2.0|[JSR 224](https://jcp.org/en/jsr/detail?id=224)|
|   | Java Architecture for XML Binding (JAXB) 2.0|[JSR 222](https://jcp.org/en/jsr/detail?id=222)|
|**Web Application**   | Java Servlet 3.0 Specification|[JRS 315](https://jcp.org/en/jsr/detail?id=315)|
|   | JavaServer Faces 2.0|[JRS 314](https://jcp.org/en/jsr/detail?id=314)|
|   | JavaServer Pages 2.1|[JRS 254](https://jcp.org/en/jsr/detail?id=245)|
|**Enterprise Application**|Enterprise JavaBeans 3.1 |[JRS 318 ](https://jcp.org/en/jsr/detail?id=318)|
|   | Java Persistence 2.0|[JRS 317](https://jcp.org/en/jsr/detail?id=317)|
|   | Java Message Service (JMS) API|[JRS 914](https://jcp.org/en/jsr/detail?id=914)|
| **Management and Security**  |Java Authentication Service Provider Interface for Containers |[JRS 196](https://jcp.org/en/jsr/detail?id=196)|
|   |Java Authorization Contract for Containers|[JRS 115](https://jcp.org/en/jsr/detail?id=115)|
|   |Java EE Application Deployment|[JRS 88 ](https://jcp.org/en/jsr/detail?id=88)|

##Ok, Ok... ¿Y Quien implementa y da funcionalidad a estas especificaciones?
##Respuesta: Los Vendors :+1: 
![vendors rules!!](https://dsolis.files.wordpress.com/2009/03/javaee5compatibleimplementations.jpg?w=510&h=522)

_____________________________________________________________________________________________________





###Caracteristicas

![](http://snag.gy/AjLtb.jpg)

_________________________________________________

###EJB Roles

La arquitectura Enterprise JavaBeans define siete roles distintos en el desarrollo de aplicaciones y ciclo de vida del despliegue. Cada Rol EJB puede ser realizada por una persona diferente. La arquitectura EJB especifica los contratos que aseguren que el producto de cada rol EJB es compatible con el producto de la Otros roles EJB. La especificación EJB se centra en aquellos contratos que se requieran para apoyar el
desarrollo y despliegue de beans enterprise.

En algunos casos, un solo persona puede realizar varios roles EJB. Por ejemplo, el contenedor Proveedor y el Proveedor de EJB Server puede ser el mismo vendedor. O un solo programador puede realizar los dos roles EJB del Proveedor Enterprise Bean y la Aplicación Essambler. En las siguientes secciones definen los siete Roles EJB.






_____________________________________________________________________________________________________

### Aplicacion JEE 6

![](http://snag.gy/LuIJl.jpg)


_______________________________________________________________________________________________________
##Un Video

[![ScreenShot](https://raw.github.com/GabLeRoux/WebMole/master/ressources/WebMole_Youtube_Video.png)](https://www.youtube.com/watch?v=1ubGahtAbP0)

