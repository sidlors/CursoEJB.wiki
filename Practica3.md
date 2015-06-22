###Practica 3

1.- Para esta practica vamos a agregar un modulo maven al proyecto con la finalidad de guardar en ellas las interfaces damos click derecho sobre nuestro proyecto

![](http://snag.gy/xqXit.jpg)

Luego buscamos Maven Module

![](http://snag.gy/MJ2ln.jpg)

New Maven Module (Darle palomita en _create a simple project_) con el nombre jee-ejb-api

![](http://snag.gy/hhrH8.jpg)

Damos finish

Y en el recién creado modulo creamos la clase _Person_


2.- Vamos a agregar esta dependencia en el modulo jee-ejb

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

3.- Clase Modelo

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


4.- **En el módulo jee-ejb**  Crearemos un servicio con un ejb llamado PersonEJB (palomeamos interfaces)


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










____________________________________________________________________________________
