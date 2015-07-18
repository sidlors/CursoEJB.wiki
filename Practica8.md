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

****

```java

```
****
```java

```


###Modulo jee-war

****

```java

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