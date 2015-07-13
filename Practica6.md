###0.1 Bajate

1. [postgresql](http://get.enterprisedb.com/postgresql/)
1. [El scritp de la BD](https://github.com/sidlors/CursoEJB/blob/master/model.sql)
1. [DbVisualizer(Opcionalmente)](https://www.dbvis.com/download/)


###0.2 Abrimos y creamos la conexión


* usuaro: postgres
* bd: postgres


Vamos a crear las tablas con las que trabajaremos esta practica, ve a eclipse en la pestaña de Data Sources Explore

![](http://snag.gy/ULHN6.jpg)


Elegimos Postgres

![](http://snag.gy/XnIqa.jpg)

Elegimos el driver correcto de la siguiente forma:

![](http://snag.gy/pniv1.jpg)


Localizamos el driver [postgresql-8.1-404.jdbc2.jar](http://pkgs.fedoraproject.org/repo/pkgs/postgresql/postgresql-8.1-404.jdbc2.jar/441d73f6f3a56c1abf8970ed79f51d28/postgresql-8.1-404.jdbc2.jar)

![](http://snag.gy/0hzvE.jpg)

Y finalmente finish

Damos clic derecho a la conexion recien creada y Open SQL Scrapbook

![](http://snag.gy/48cy3.jpg)


Selecciona la base y conexion 

![](http://snag.gy/x8MZw.jpg)


Pega el script para crear las tablas y correlo

![](http://snag.gy/svbgX.jpg)


Crea una nueva conexion ahora con los siguientes parametros

![](http://snag.gy/BALLK.jpg)


En adelante esta sera nuestra Conexion con la que trabajaremos

###0.3 Bajamos el Arquetipo 2 


[Certificatic arquetipo 2](https://github.com/sidlors/CursoEJB/tree/master/13-Transactions/archetype-certificatic-final)


###0.4 Generamos Proyecto apartir de nuestro arquetipo 2



>mvn archetype:generate -DarchetypeCatalog=local

```
[INFO] No archetype defined. Using maven-archetype-quickstart (org.apache.maven.archetypes:maven-archetype-quickstart:1.0)
Choose archetype:
1: local -> mx.certificatic.practicas:archetype-certificatic-archetype (archetype-certificatic-archetype)
2: local -> mx.certificatic.practicas:archetype-certificatic-final-archetype (archetype-certificatic-final-archetype)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 2
Define value for property 'groupId': : mx.certificatic.practicas
Define value for property 'artifactId': : practica-13
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mx.certificatic.practicas: :
Confirm properties configuration:
groupId: mx.certificatic.practicas
artifactId: practica-13
version: 1.0-SNAPSHOT
package: mx.certificatic.practicas
 Y: :
```

###0.5 Importamos a nuestro eclipse el proyecto recien creado, configuramos el run, maven


![](http://snag.gy/jujCq.jpg)

Asegurate que cada modulo del proyecto tenga la siguiente estructura de carpetas, crealas de ser necesario


![](http://snag.gy/TGJxd.jpg)


En el modulo jee-jpa vamos a darle clic derecho -> propiedades

![](http://snag.gy/ojnhR.jpg)

Seleccionamos JPA 2.0 (y nos pide algunas configuraciones adicionales)

![](http://snag.gy/gHrw7.jpg)



Configuramos la construccion por maven desde eclipse:

![](http://snag.gy/CYINR.jpg)


Asegurate de tener la siguiente salida:

```

[INFO] Reactor Summary:
[INFO] 
[INFO] Arquetipo de Certificatic ......................... SUCCESS [0.143s]
[INFO] jee-ejb-api ....................................... SUCCESS [0.633s]
[INFO] jee-ejb ........................................... SUCCESS [0.150s]
[INFO] jee-jpa ........................................... SUCCESS [0.031s]
[INFO] jee-war ........................................... SUCCESS [0.299s]
[INFO] Java Enterprise Application JEE 6 ................. SUCCESS [0.484s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.879s
[INFO] Finished at: Mon Jul 13 11:27:33 CDT 2015
[INFO] Final Memory: 11M/158M
[INFO] ------------------------------------------------------------------------


```



1) Damos clic derecho sobre el modulo jee-jpa

![](http://snag.gy/qefR2.jpg)

Elegimos la conexion recien creada "certificatic"
![](http://snag.gy/4pSZu.jpg)

Luego en la pantalla de las relaciones por favor asegúrate que las propiedades sean mapeadas en singular

![](http://snag.gy/kyxMB.jpg)

Lo mas importante de esta pantalla es que este seleccionado Auto y ArrayList como estructura para la relación "one to Many"  y el package es mx.certificatic.practica.model


![](http://snag.gy/IN1g9.jpg)

dale finish a esta pantalla y listo ya tenemos nuestras entities en nuestro proyecto jee-jpa

![](http://snag.gy/ibS1d.jpg)


Quedando mas o menos asi

![](http://snag.gy/MIvot.jpg)



Adicionalmente agrega las siguientes librerias que dan el soporte Hibernate

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>mx.certificatic.practicas</groupId>
		<artifactId>practica-13</artifactId>
		<version>1.0-SNAPSHOT</version>
	</parent>
	<artifactId>jee-jpa</artifactId>


	<dependencies>

		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-c3p0</artifactId>
			<version>4.2.1.Final</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-entitymanager</artifactId>
			<version>4.2.1.Final</version>
		</dependency>

		<dependency>
			<groupId>postgresql</groupId>
			<artifactId>postgresql</artifactId>
			<version>8.1-404.jdbc3</version>
		</dependency>

		<dependency>
			<groupId>commons-dbcp</groupId>
			<artifactId>commons-dbcp</artifactId>
			<version>1.2.2</version>
		</dependency>
		<dependency>
			<groupId>commons-logging</groupId>
			<artifactId>commons-logging</artifactId>
			<version>1.1.3</version>
		</dependency>
		<dependency>
			<groupId>log4j</groupId>
			<artifactId>log4j</artifactId>
			<version>1.2.17</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-tools</artifactId>
			<version>4.0.0-CR1</version>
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

3) Vamos a ver el archivo Persistence que es con el que trabaja JPA, en este caso tenemos ya mapeadas las clases entities, por favor termina de completar el codigo para que te quede de la siguiente forma:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
	<persistence-unit name="jee-jpa"  transaction-type="JTA">
	 <provider>org.hibernate.ejb.HibernatePersistence</provider>
      <jta-data-source> java:app/jdbc/certificatic</jta-data-source>
		<class>mx.certificatic.practica.model.Alumno</class>
		<class>mx.certificatic.practica.model.Curso</class>
		<class>mx.certificatic.practica.model.Grupo</class>
		<class>mx.certificatic.practica.model.Horario</class>
		<class>mx.certificatic.practica.model.Instructor</class>
		<properties>
			<property name="hibernate.connection.username" value="postgres"/>
			<property name="hibernate.connection.password" value="Semeolvid0"/>
			<property name="hibernate.connection.url" value="jdbc:postgresql://localhost:5432/certificatic"/>
			<property name="hibernate.connection.driver_class" value="org.postgresql.Driver"/>
			<property name="hibernate.dialect" value="org.hibernate.dialect.Ingres9Dialect"/>
		</properties>
	</persistence-unit>
</persistence>
```

En el archivo de configuración de JPA persistence.xml anterior le estamos diciendo a JPA que las Transacciones seran manejadas por JTA, que el proveedor que implementa JPA es Hibernate, y que los datos de conexion son los que estan en las properties, adicional le estamos diciendo que una vez deployado el proyecto lo vamos a referenciar el data soruces con jdbc/certificatic.


Vamos pues a ver los detalles de como funciona todo en conjunto.


4) En un escenario típico es necesario crear una capa de acceso a los datos, también conocido como DAO's (Vease el patrón de diseño DAOS) 


Hibernate con el uso de Jboss Tools que instalamos en la practica 2, tiene incorporado una utileria que facilita esta labor, ve a Window -> Open Perspective -> Other...

![](http://snag.gy/K0Jez.jpg)

Elegimos Hibernate

![](http://snag.gy/MB5EI.jpg)

Abre el icono de jee-jpa

![](http://snag.gy/wU5DZ.jpg)


Luego busca el siguiente icono

![](http://snag.gy/M18p1.jpg)

Nueva Configuracion de Hibernate generator

![](http://snag.gy/TKLgQ.jpg)

En console configuration pestaña Main:

 1. proyecto jee-jpa y el 
 1. output directory selecciona \jee-jpa\src\main\java
 1. Selecciona Reverse engineer from JDBC Conection
 1. package mx.certificatic.practica.persistencia.daos
![](http://snag.gy/28HiP.jpg)

En la pestana exporters:

 1. Selecciona DAO code
![](http://snag.gy/CFwiM.jpg)

Run y checa los nuevos elementos generados por la herramienta




En el componente web de nuestro proyecto  vamos a agregar la siguiente carpeta

![](http://snag.gy/AskoP.jpg)

en el vamos a crear el siguiente archivo llamado glassfish-resources.xml

![](http://snag.gy/kvnif.jpg)

Su contenido es

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE resources PUBLIC "-//GlassFish.org//DTD GlassFish Application Server 3.1 Resource Definitions//EN" "http://glassfish.org/dtds/glassfish-resources_1_5.dtd">
<resources>
    <jdbc-connection-pool allow-non-component-callers="false" associate-with-thread="false" connection-creation-retry-attempts="0"
                          connection-creation-retry-interval-in-seconds="10" connection-leak-reclaim="false" 
                          connection-leak-timeout-in-seconds="0" connection-validation-method="auto-commit" 
                          datasource-classname="com.mysql.jdbc.jdbc2.optional.MysqlDataSource" fail-all-connections="false" 
                          idle-timeout-in-seconds="300" is-connection-validation-required="false" is-isolation-level-guaranteed="true" 
                          lazy-connection-association="false" lazy-connection-enlistment="false" match-connections="false" 
                          max-connection-usage-count="0" max-pool-size="32" max-wait-time-in-millis="60000" name="embeddedConnPool" 
                          non-transactional-connections="false" pool-resize-quantity="2" res-type="javax.sql.DataSource" 
                          statement-timeout-in-seconds="-1" steady-pool-size="8" validate-atmost-once-period-in-seconds="0" 
                          validation-table-name="DUAL" wrap-jdbc-objects="false">
        <property name="URL" value="jdbc:mysql://localhost:3306/mylocal_dev"/>
        <property name="User" value="root"/>
        <property name="Password" value="mysql"/>
    </jdbc-connection-pool>
    <jdbc-resource jndi-name="java:app/jdbc/embeddedDS" pool-name="embeddedConnPool" enabled="true" />
</resources>
```




```java

package com.tutorialspoint.entity;
 
import java.io.Serializable;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.EntityListeners;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;
 
@Entity
@Table(name="books")
public class Book implements Serializable{
    
   private int id;
   private String name;
 
   public Book(){        
   }
 
   @Id
   @GeneratedValue(strategy= GenerationType.IDENTITY)
   @Column(name="id")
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
}

```


2) Nuestra Clase para Realizar AOP __BookCallbackListener.java__ 

```java
package com.tutorialspoint.callback;

import javax.persistence.PrePersist;
import javax.persistence.PostLoad;
import javax.persistence.PostPersist;
import javax.persistence.PostRemove;
import javax.persistence.PostUpdate;
import javax.persistence.PreRemove;
import javax.persistence.PreUpdate;
import com.tutorialspoint.entity.Book;

public class BookCallbackListener {
    
   @PrePersist
   public void prePersist(Book book){
      System.out.println("BookCallbackListener.prePersist:" 
         + "Book to be created with book id: "+book.getId());
   }

   @PostPersist
   public void postPersist(Object book){
      System.out.println("BookCallbackListener.postPersist::"
         + "Book created with book id: "+((Book)book).getId());
   }

   @PreRemove
   public void preRemove(Book book)
   {
      System.out.println("BookCallbackListener.preRemove:"
         + " About to delete Book: " + book.getId());
   }

   @PostRemove
   public void postRemove(Book book)
   {
      System.out.println("BookCallbackListener.postRemove::"
         + " Deleted Book: " + book.getId());
   }

   @PreUpdate
   public void preUpdate(Book book)
   {
      System.out.println("BookCallbackListener.preUpdate::"
         + " About to update Book: " + book.getId());
   }

   @PostUpdate
   public void postUpdate(Book book)
   {
      System.out.println("BookCallbackListener.postUpdate::"
         + " Updated Book: " + book.getId());
   }

   @PostLoad
   public void postLoad(Book book)
   {
      System.out.println("BookCallbackListener.postLoad::"
         + " Loaded Book: " + book.getId());
   }
}

```