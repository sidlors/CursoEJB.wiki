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

****

```java

```

****

```java

```
###Modulo jee-ejb-api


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

De dispara el timer programado


Cual es la conclusion??