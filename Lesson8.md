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

>Se necesita un proveedor de JPA para utilizar la API de persistencia de Java, dos populares proveedores de JPA son [Hibernate](http://hibernate.org/) y [EclipseLink](https://eclipse.org/eclipselink/)

___________________________________________
###Caracteristicas de JPA

![](http://snag.gy/HtQI0.jpg)


_____________________________________
##Transacciones

_Las transacciones son una técnica probada para la simplificación de programación de aplicaciones.las transacciones liberan al programador de aplicación el tratar con los complejos problemas de recuperación de errores y la programación multi-usuario. Si el programador de una plicación utiliza transacciones, el programador divide el trabajo de la aplicación en unidades llamadas transacciones. El sistema transaccional asegura que una unidad de trabajo, ya sea completado totalmente o se deshace  totalmente. Además, las transacciones hacen posible que el programador diseñe la aplicación como si funcionara en un entorno que ejecuta unidades de trabajo en serie._

Por lo tanto una transacción representa un grupo de actividades que deberán ser realizadas como una sola unidad de trabajo, esto da a la transacción un "_valor binario_" ; exitoso si y solo si todos las actividades miembro del grupo son exitosas. 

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

**Es el atributo por default** en caso de no tener atributo de transacción especificada le indica al contenedor que  tiene que ejecutarse con una transacción. **Si ya tiene una transacción** activa y se solicita un método con esta etiqueta se le considera parte de la transacción, es decir** se adjunta a dicha transacción pre iniciada**, **en caso de no existir una transacción por parte del solicitante entonces una nueva transacción sera empezada**. Es otras palabras, si resulta exitoso o falla la transacción se propagara a esta transacción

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

El atributo transaccional ‘Requires New’ **empezara una nueva transacción (independientemente de alguna preexistente)**. Este atributo puede ser aplicado a aquellos métodos de negocio cuyo resultado es independiente del método anotado con ‘Requires New’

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

Este tipo de manejo de transacción **se le puede ver como un comodín**, si la transacción existe se adjunta a ella, en caso de no existir previamente continua su operación sin contexto sin arrojar excepción.

###Not Supported
![](http://snag.gy/YwDAm.jpg)

Este tipo de transacción puede ser usado para escenarios donde una parte de las operaciones del negocio no deben ser ejecutadas en absoluto en un contexto transaccional, **si el código invocador es parte de una transacción entonces la transacción queda suspendida** y continua una vez que la ejecución del método que esta anotado con  _‘Not Supports’_ es completado. **en caso de que el código invocador no sea parte de alguna transacción, entonces los métodos serian ejecutados fuera del contexto transaccional**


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

Es usada cuando nos queremos asegurar que algunos métodos de negocio deban ser ejecutados como parte de una transacción. **Si el código que llama no es parte de una transacción entonces una excepción sera lanzada**. Echemos un vistazo al código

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

Es rara vez usada este tipo de atributo transaccional **arrogaría una excepción al código invocante si como parte de una transacción activa llama a un método anotado con ‘Never’.**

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


###Restricciones

![](http://snag.gy/gzQg2.jpg) 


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

    private void identifyCustomerAccount()throws InvalidCustomerAccountException {
    }
 
    private void makeBillPayment() throws PaymentException{

    }

    private void provideBillDetailsInfo() throws IncorrectBillDetailsException{

    }
}
```

@TransactionManagement(BEAN) le indica al contenedor que las transacciones seran manejadas por el Bean. 

El ejemplo anterior muestra cómo utilizar BMT con la ayuda de la interfaz UserTransaction. UserTransaction proporciona un único punto de entrada para la gestión de transacciones por bean  y para obtener una referencia válida a esta interfaz se usa la anotación @Resource. Para indicar el comienzo lógico de una transacción, el método begin () es llamado, del mismo modo hay commit () y rollback () indicando que la operación tiene éxito o el fracaso, respectivamente. Ten en cuenta que en el caso anterior, cada vez que nos encontramos con un escenario de excepción, se indica que la operación es un fracaso llamando al método rollback(). El fragmento de código para las clases de excepciones relacionadas se dan a continuación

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

Es importante entender el efecto de excepciones cuando se trata de métodos de negocio transaccionales. En el contexto de los granos de la empresa, las excepciones pueden clasificarse ya sea como excepción del sistema o de excepción de aplicación.

###System Exception

![](http://snag.gy/jiFQt.jpg)


El comportamiento predeterminado del EJB Container es hacer _rollback_ siempre que se produce una excepción de sistema. Cualquier excepción que es una subclase de RuntimeException o RemoteException será clasificado y tratado como una excepción del sistema. Este es el manejo por default de excepciones con las transacciones CMT. Cuando se encuentra un error en el sistema, el cliente siempre percibirá esa excepción como una instancia de EJBException o RemoteException. 

Sin embargo en el caso de transacciones BMT, le corresponde a la aplicación la forma de como manejar la excepción del sistema, a pesar de que es considerado como una mala práctica de programación cachar una excepción del sistema y no realizar _rollback_.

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

En la excepción anterior, aunque NullPointerException es una excepción del sistema (NullPointerException es una instancia de RuntimeException), estamos haciendo una confirmación llamando al método commit() de la transacción y eso es una pésima mal practica.

###Application Exception

Excepciones de aplicación generalmente se tiran cuando se hizo el intento de ejecutar un método de negocio produce un error debido a que durante el curso de la ejecución se identifica que un poco de lógica de negocio que salió mal.
De forma predeterminada, cuando se lanza un error de aplicación, el contenedor no deshacer la transacción en contraste con las excepciones del sistema. También se llegó a la excepción de su cliente en su forma regular, es decir, diferente de las excepciones del sistema, donde la fuente de la excepción será envuelto, ya sea como error EJBException o RemoteException.


![](http://snag.gy/tvKNL.jpg)

Puede haber casos en los que queremos hacer _rollback_ de transacciones para una excepción de aplicación. En el caso de una transacción gestionada Bean, este escenario es directa ya que la aplicación tiene el control sobre el Transacción con solo llamar al método rollback (). Sin embargo, CMT la situación se vuelve muy complicada y la anotación viene al rescate @ApplicationException. Por ejemplo, consideremos que en el ejemplo de la transferencia de dinero, si la cantidad suficiente no está disponible en la cuenta de origen, entonces queremos lanzar una excepción personalizada llamada InsufficientFundsException y también para _rollback_ a la transacción.


```java
@ApplicationException(rollback=true)

public class InsufficientFundsException extends Exception{

    public InsufficientFundsException(String message){

    }

}
```

En el fragmento de código anterior, hemos creado una excepción personalizada  con la anotación @ApplicationException y el atributo rollback=true. Esto asegura que para un método de negocio que declare en su forma el lanzamiento de la excepción y  cuando se efectué esta excepción durante en la ejecución de la operación del negocio, el contenedor llamara al rollback de la transacción.

###Persistence Context and Entity Manager

Estrechamente asociadas con transacciones EJB son los Entity Manager  y Persistance Context. Entity Manager es una interfaz para la gestión de las entidades que, Persistencia El contexto es una anotación que se puede aplicar en casos gestor de la entidad. La anotación tiene nombre, persistencia nombre de la unidad y el tipo. El nombre de la unidad de persistencia, si se especifica debe coincidir con el nombre de la unidad que se define en el archivo persistence.xml. Contexto de persistencia puede ser ya sea con ámbito de transacción o extendido con ámbito. Si el contexto de persistencia opera en ámbito de transacción, entonces significa que las entidades que están asociados con el contexto de persistencia tienen el tiempo de vida igual a la de la transacción. Es decir, cuando la transacción termina, los cambios realizados a las entidades no conseguirá notificarán al contexto de persistencia. Sin embargo, en el caso de la contexto de persistencia extendida, las entidades se unen a la contexto de persistencia incluso después de la finalización de la transacción. Las entidades serán separados del contexto de persistencia sólo cuando el método close () se llama en el objeto Administrador de la Entidad.
Considere el siguiente fragmento de código,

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
Tenga en cuenta que la referencia gestor de la entidad se inyecta por el contenedor, ya que se anota con la anotación @PersistenceContext . Si el nombre de la unidad persistente no se especifica como parte de la anotación, por default, se toma el archivo persistence.xml para encontrar el nombre de la persistencia. El contenido del persistence.xml es la siguiente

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

###Momentos especiales que se agregan al ciclo de vida de un stateful

![](http://snag.gy/vMmsG.jpg)


* void afterBegin(): Notifica a un session bean cuando una transacción va a comenzar.
* void afterCompletion( boolean committed): Notifica que una transacción ha finalizado y te informa si se hizo  commit o rollback
* void beforeCompletion(): Antes de que termine la transacción.


###CMT -  setRollbackOnly()


* Cuando estamos en una transacción CMT, podemos hacer uso del método del EJBContext setRollbackOnly()
* Esto significa que desde el momento que se llama al método setRollbackOnly() y al termino de la transacción con comit no se guardaran los cambios

![](http://snag.gy/w0ABd.jpg)