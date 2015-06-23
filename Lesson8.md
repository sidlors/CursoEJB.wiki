##JPA & Transactions
Objetivos

Después de completar esta lección, usted debería ser capaz de:
* Describir el papel de Java Persistence API (JPA) en una aplicación Java EE
* Definir Object-Relational Mapping (ORM) y cómo APP proporciona un marco para apoyar ORM
* Utilice JPA para crear, leer, actualizar y eliminar entidades de base de datos (CRUD operations)
* Crear y utilizar consultas en JPA

##JPA

###Ventajas de usar JPA 2.0


* No es necesario para crear objetos de acceso a datos complejos (DAO).
* La API le ayuda a gestionar las transacciones. Código que interactúa con cualquier 
* Usted escribe basados en estándares base de datos relacional, liberándole de código específico del proveedor.
* Usted puede evitar SQL y en su lugar utilizar un lenguaje de consulta que utiliza sus nombres y propiedades de la clase.
* Puede usar y administrar POJOs.
* Puede utilizar JPA para la persistencia en una aplicación de escritorio

>- Se necesita un proveedor de JPA para utilizar la API de persistencia de Java.
- Dos proveedores populares de JPA son EclipseLink e Hibernate
___________________________________________
###Caracteristicas de JPA

![](http://snag.gy/HtQI0.jpg)


_____________________________________
##Transacciones

Una Transacción representa un grupo de actividades que deberán ser realizadas como una sola unidad de trabajo, esto da a la transacción un "_valor binario_" ; exitoso si y solo si todos las actividades miembro del grupo son exitosas y si una de dichas operaciones miembro del grupo falla entonces la transacción completa sera fallida también. 

###Container managed transactions in EJB 3.0 (CMT)


Es posible que las aplicaciones (.ear) indiquen que las transacciones serán manejadas por el contenedor, la responsabilidad del desarrollador es especificar en anotaciones(o en archivo de configuración) el comportamiento de las transacciones

###Transactional Attributes

El manejo de transacciones son soportadas a través de 7 atributos:

* Required
* Requires New
* Supports
* Not Supported
* Mandatory
* Never

###Required

![](http://snag.gy/ZwUxq.jpg)

Es el atributo por default en caso de no tener atributo de transacción especificada le indica al contenedor que  tiene que ejecutarse con una transacción. Si ya tiene una transacción activa y se solicita un método con esta etiqueta se considera parte de la transacción, es decir se adjunta a dicha transacción pre iniciada, en caso de no existir una transacción por parte del solicitante entonces una nueva transacción sera empezada. Es otras palabras, si resulta exitoso o falla la transacción se propagara a esta transacción

```java
package net.javabeat.articles.ejb.txnmgmt.container.required;
import javax.ejb.Stateless;
import javax.ejb.TransactionAttribute;
import javax.ejb.TransactionAttributeType;
import javax.ejb.TransactionManagement;
import javax.ejb.TransactionManagementType;

@Stateless
@TransactionManagement(TransactionManagementType.CONTAINER)
public class EmployeeDetailBean implements EmployeeDetailLocal {

    @TransactionAttribute(TransactionAttributeType.REQUIRED)
    public void createEmployeeDetail() {

    }
}
```

Observemos que en el método createEmployee(), se espera que sea creado antes de crear el Objeto _detalle empleado__ (employee detai). y de esa forma si hay una excepción antes del retorno del método ‘createEmployee()’ entonces el objeto _employee detail__  no sera creado.

###Requires New

![](http://snag.gy/T3IUw.jpg)

El atributo transaccional ‘Requires New’ empezara una nueva transacción (independientemente de alguna preexistente). Este atributo puede ser aplicado a aquellos métodos de negocio cuyo resultado es independiente del método anotado con ‘Requires New’

```java
package net.javabeat.articles.ejb.txnmgmt.container.requiresnew;

import javax.ejb.Stateless;
import javax.ejb.TransactionAttribute;
import javax.ejb.TransactionAttributeType;
import javax.ejb.TransactionManagement;
import javax.ejb.TransactionManagementType;

@Stateless
@TransactionManagement(TransactionManagementType.CONTAINER)
public class DepartmentBean implements DepartmentBeanRemote {

    @TransactionAttribute(TransactionAttributeType.REQUIRES_NEW)
    public void createDepartment() {
    }
}
```
El el código anterior tenemos un método de negocio que crea un objeto departamento y el método es anotado con el atributo _‘Requires New’_. Ahora vemos el siguiente código:

```java
package net.javabeat.articles.ejb.txnmgmt.container.requiresnew;

import javax.ejb.EJB;
import javax.ejb.Stateless;

@Stateless
public class EmployeeBean implements EmployeeBeanRemote {

    @EJB
    private DepartmentBeanRemote departmentBean;

    public void createEmployee() {
        // Create employee object here
        departmentBean.createDepartment();
       // Assign the newly created department object to the employee object
    }
}
```
Aquí tenemos el método con la lógica de creación de un empleado,  notese que se manda a llamar al ejb que encapsula la lógica de creación de departamentos. Vamos a suponer que en la creación del empleado queremos también crear un nuevo departamento y al empleado. Ahora imaginemos que la transacción falla antes de regresar de regreso del método __createEmployee()__, en cuyo caso, la creación del departamento no sera echada atrás (rolled back) ya que el proceso de creación del departamento esta en una transacción separada. esto significa también que cuando creamos diferente empleados podemos asignárselo a un departamento ya creado.

###Supports
![](http://snag.gy/siYzs.jpg)

Este tipo de manejo de transacción se le puede ver como un comodín, si la transacción existe se adjunta a ella, en caso de no existir previamente continua su operación sin contexto sin arrojar excepción.

###Not Supported
![](http://snag.gy/YwDAm.jpg)

Este tipo de transacción puede ser usado para escenarios donde una parte de las operaciones del negocio no deben ser ejecutadas en absoluto en un contexto transaccional, si el código invocador es parte de una transacción entonces la transacción queda suspendida y continua una vez que la ejecución del método que esta anotado con  _‘Not Supports’_ es completado. en caso de que el código invocador no sea parte de alguna transacción, entonces los métodos serian ejecutados fuera del contexto transaccional


```java
package net.javabeat.articles.ejb.txnmgmt.container.requiresnew.notsupported;

import javax.ejb.Stateless;
import javax.ejb.TransactionAttribute;
import javax.ejb.TransactionAttributeType;
import javax.ejb.TransactionManagement;
import javax.ejb.TransactionManagementType;

@Stateless
@TransactionManagement(TransactionManagementType.CONTAINER)
public class MailSenderBean implements MailSenderLocal {

    @TransactionAttribute(TransactionAttributeType.NOT_SUPPORTED)
    public void sendMail() {
    }

}
```

En el código anterior tenemos modelado un sesion bean que envía correo, supongamos que este bean sera usado como parte de el proceso de registro de algún usuario, osea, una vez registrado la aplicación intentara enviar un correo llamando a este bean, ya que la operación de enviar un correo a un consumidor no es parte de la transacción, el método es anotado con el atributo de __'Not Supported'__ Vamos a echar un vistazo al código invocador:

```java
package net.javabeat.articles.ejb.txnmgmt.container.requiresnew.notsupported;

import javax.ejb.EJB;
import javax.ejb.Stateless;

@Stateless
public class UserRegistrationBean implements UserRegistrationLocal {

    @EJB
    private MailSenderLocal mailSenderBean;

    public void registerUser() {

        // Do user registration here
        mailSenderBean.sendMail();
    }
}

```

###Mandatory

![](http://snag.gy/QeGRI.jpg)

Es usada cuando nos queremos asegurar que algunos métodos de negocio deban ser ejecutados como parte de una transacción. Si el código que llama no es parte de una transacción entonces una excepción sera lanzada. Echemos un vistazo al código

```java
package net.javabeat.articles.ejb.txnmgmt.container.mandatory;

import javax.ejb.Stateless;
import javax.ejb.TransactionAttribute;
import javax.ejb.TransactionAttributeType;
import javax.ejb.TransactionManagement;
import javax.ejb.TransactionManagementType;

@Stateless
@TransactionManagement(TransactionManagementType.CONTAINER)
public class MoneyTransferBean implements MoneyTransferLocal {

    @TransactionAttribute(TransactionAttributeType.REQUIRES_NEW)
    public void transferMoney() {

        deductMoneyFromSource();
        addMoneyToDestination();
    }

    @TransactionAttribute(TransactionAttributeType.MANDATORY)
    public void deductMoneyFromSource() {
    }

    @TransactionAttribute(TransactionAttributeType.MANDATORY)
    public void addMoneyToDestination() {
    }
}
```

Tenemos definidos 3 métodos de negocio ‘transferMoney’, ‘deductMoneyFromSource’ and ‘addMoneyToDestination’. Si asumimos que los métodos  ‘deductMoneyFromSource’ and ‘addMoneyToDestination’ deberán ser parte de alguna transacción ‘transferMoney’, entonces estos metodo tiene que ser anotados con la anotacion de atributo ‘Mandatory’. Esto nos asegura que los métodos ‘deductMoneyFromSource’ y ‘addMoneyToDestination’ no puedan ser ejecutados sin un contexto transacional.

###Never

![](http://snag.gy/oHcw0.jpg)

Es rara vez usada este tipo de atributo transaccional arrogaría una excepción al código invocante si como parte de una transacción activa llama a un método anotado con ‘Never’.

```java
package net.javabeat.articles.ejb.txnmgmt.container.never;

import javax.ejb.Stateless;
import javax.ejb.TransactionAttribute;
import javax.ejb.TransactionAttributeType;
import javax.ejb.TransactionManagement;
import javax.ejb.TransactionManagementType;

@Stateless
@TransactionManagement(TransactionManagementType.CONTAINER)
public class DataLoaderBean implements DataLoaderLocal {

    @TransactionAttribute(TransactionAttributeType.NEVER)
    public void loadDataFromXml(String xmlFilename) {
    }

    @TransactionAttribute(TransactionAttributeType.NEVER)
    public void loadDataFromFlatFile(String filename) {
    }

}
```

En el ejemplo anterior, tenemos métodos para cargar datos de una recurso no transaccional como lo es un archivo del file system,  por lo tanto le hemos dado el atributo ‘Never’.


###Bean Managed transactions in EJB 3.0

Ahora veamos como se usa Bean Managed Transaccions (BMT) en el uso practico sigue habiendo escenarios donde el control explicito en el manejo de las transacciones se requiere a nivel aplicativo este control incluye iniciar una transacción, confirmar transacción en caso de éxito o realizar un _rollback_ en un escenario fallido.

veamos el siguiente ejemplo

```java
package net.javabeat.articles.ejb.txnmgmt.bean;
import javax.annotation.Resource;
import javax.ejb.Stateless;
import javax.ejb.TransactionManagement;
import javax.ejb.TransactionManagementType;
import javax.transaction.UserTransaction;

@TransactionManagement(value=TransactionManagementType.BEAN)
@Stateless
public class BillPaymentBeanBean implements BillPaymentBeanLocal {
    @Resource
    private UserTransaction userTransaction;
 
    public void payBill() throws Exception{
        try{

            userTransaction.begin();
 
            provideBillDetailsInfo();
            identifyCustomerAccount();
            makeBillPayment();
            userTransaction.commit();
        }catch (IncorrectBillDetailsException exception){
            userTransaction.rollback();

        }catch (InvalidCustomerAccountException exception){

            userTransaction.rollback();
        }catch (PaymentException exception){
            userTransaction.rollback();
        }

    }

    private void identifyCustomerAccount()
        throws InvalidCustomerAccountException {
    }
 
    private void makeBillPayment() throws PaymentException{
    }

    private void provideBillDetailsInfo()
        throws IncorrectBillDetailsException{
    }
}
```

@TransactionManagement(BEAN) le indica al contenedor que las transacciones seran manejadas por el Bean. The above example shows how to use BMT with the help of UserTransaction interface. UserTransaction provides a single entry point for managing bean managed transactions and to obtain a valid reference to this interface, the annotation @Resource can be used. This makes sure that the container populates the UserTransaction reference and makes it available. To signal the logical beginning of a transaction, the method begin() can be used. Similarly there are commit() and rollback() signaling that the transaction is successful or failure respectively. Note that in the above example case, whenever we encounter a exception scenario, we indicate that the transaction is a failure by calling the rollback() method. The code snippet for the related exception classes are given below.

```java
package net.javabeat.articles.ejb.txnmgmt.bean;

public class IncorrectBillDetailsException extends Exception{

}

package net.javabeat.articles.ejb.txnmgmt.bean;

public class InvalidCustomerAccountException extends Exception {

}

package net.javabeat.articles.ejb.txnmgmt.bean;

public class PaymentException extends Exception{

}
```
###Handling Exceptions in EJB 3.0

It is important to understand the effect of exceptions when dealing with transactional business methods. In the context of Enterprise beans, exceptions can be either classified as System Exception or Application Exception.

###System Exception

The default behaviour of the EJB Container is to rollback the transaction whenever a System exception occurs. Any Exception that is a subclass of RuntimeException or RemoteException will be classified and treated as a System exception. This is the default exception handling when the transaction is managed by the container. When a system error is encountered, the calling client will always perceive that exception as a instance of EJBException or RemoteException. However in the case of Bean managed transactions, it is upto the application as how to handle the system exception, though it is considered as a bad programming practice to catch a system exception and not performing a rollback. For example, consider the following code snippet

```java
@Resource
private UserTransaction transaction;
public void someBizMethod(){
    try{

        transaction.begin();

    }catch (NullPointerException npe){

        transaction.commit();

    }
}
```

In the above exception, even through NullPointerException is a system exception (because NullPointerException is an instance of RuntimeException), we are making a commit by calling the transaction’s commit() method.

###Application Exception

Application exceptions are generally thrown when the attempt is made to execute a business method results in an error because during the course of the execution it is identified that some business logic went wrong. For example, while performing money transfer between two accounts it is mandatory that sufficient funds have to be present in the source account. An application error can be thrown during the execution of this business method because of insufficient funds. By default when an application error is thrown, the container won’t rollback the transaction as opposed to System exceptions. Also the exception will be reached its client in its regular form, i.e unlike System exceptions, where the source of the exception will be wrapped as either EJBException or RemoteException.
There can be cases where we want to make the transaction rollback for an application exception. In the case of a Bean managed transaction, this scenario is straight-forward, as the application has the control over the UserTransaction. Rolling the transaction would be as simple to call the method rollback(). However, in the case of the Container managed transactions, the situation becomes quite tricky and the annotation @ApplicationException comes to the rescue. For example, let us consider that in the example of money transfer, if sufficient amount is not available in the source account, then we want to throw a customized exception called InsufficientFundsException and also to rollback the transaction.


```java
@ApplicationException(rollback=true)

public class InsufficientFundsException extends Exception{

    public InsufficientFundsException(String message){

    }

}
```
In the above code snippet, we have created a customized exception along with the annotation Application Exception with the attribute rollback set to true. This ensures that for a business method, that declares this exception at the throws clause, when this exception is encountered during the execution of the business operation, the container will request for a transaction rollback.

###Persistence Context and Entity Manager

Closely associated with EJB transactions are Entity Manager and Persistence Contexts. Entity Manager is an interface for managing entites whereas Persistence Context is an annotation that can be applied on Entity Manager instances. The annotation has name, persistence unit name and type. The persistence unit name, if specified has to match the unit name that is defined in the persistence.xml file. Persistence context can either be transaction scoped or extended scoped. If the persistence context operates in transaction scope, then it means that the entities that are associated with the persistence context have the life-time equal to that of the transaction. That is, when the transaction ends, any changes done to the entities wont get notified to the persistence context. However, in the case of the extended persistence context, the entities will be attached to the persistence context even after the completion of the transaction. The entities will be detached from the persistence context only when the method close() is called on the Entity Manager object.
Consider the following piece of code,

```java
package net.javabeat.articles.ejb.transactions.application;

import java.util.List;
import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;

@Stateless
public class ApplicationFacade implements ApplicationFacadeRemote {
 
    @PersistenceContext
    private EntityManager em;
    public void create(Application application) {

        em.persist(application);

    }
 
    public void edit(Application application) {
        em.merge(application);
    }
 
    public void remove(Application application) {

        em.remove(em.merge(application));

    }

    public Application find(Object id) {

        return em.find(Application.class, id);

    }


    public List findAll() {

        return em.createQuery("select object(o) from Application as o").getResultList();

    }
}
```
Note that the entity manager reference is injected by the container as it is annotated with @PersistenceContext annotation. If the persistent unit name is not specified as part of the annotation, then by default, the file name persistence.xml will be looked up for finding the persistence name. The contents of the persistence.xml is given below

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="1.0" xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_1_0.xsd">
  <persistence-unit name="Application-ejbPU" transaction-type="JTA">
    <provider>oracle.toplink.essentials.PersistenceProvider</provider>
    <jta-data-source>new</jta-data-source>
    <exclude-unlisted-classes>false</exclude-unlisted-classes>
    <properties>
      <property name="toplink.ddl-generation" value="drop-and-create-tables"/>
    </properties>
  </persistence-unit>
</persistence>
```

###Conclusion

This article started by exploring the various techniques of managing transactions in an EJB environment – namely the Container Managed transactions and Bean managed transactions. The various transactional attributes that are applicable for contained managed transactions are given a healthier discussion under the section ‘Transactional attributes’. Also for easier understanding, many sample code snippets were presented for illustration. Then the article went on with discussing the usage the Bean managed transactions. Because it is essential to understand the impact of exception handling with respect to transactions, the final section of the article explained the exception handling mechanisms for System Exceptions and Application Exceptions.