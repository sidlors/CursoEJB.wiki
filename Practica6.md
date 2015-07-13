###0.1 Bajate

1. [postgresql](http://get.enterprisedb.com/postgresql/)
1. [El scritp de la BD](https://github.com/sidlors/CursoEJB/blob/master/model.sql)
1. [DbVisualizer(Opcionalmente)](https://www.dbvis.com/download/)


###0.2 Abrimos y creamos la conexión


* usuaro: postgres
* bd: postgres


###0.3 Bajamos el Arquetipo 2 


[Certificatic arquetipo 2](https://github.com/sidlors/CursoEJB/tree/master/13-Transactions/archetype-certificatic-final)




1) Damos clic derecho sobre el modulo jee-jpa

![](http://snag.gy/qefR2.jpg)

Elegimos la conexion recien creada "certificatic"
![](http://snag.gy/4pSZu.jpg)

Luego en la pantalla de las relaciones por favor asegurate que las propiedades sean mapeadas en singular

![](http://snag.gy/kyxMB.jpg)

Lo mas importante de esta pantalla es que este seleccionado Auto y ArrayList como estructura para la relación "one to Many"

![](http://snag.gy/Xnz3O.jpg)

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