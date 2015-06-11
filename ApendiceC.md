#Resumen de Anotaciones



|  Name | Use   | Documentation  |
|---|---|---|
|  @Stateless |Specifies that a given ejb class is a stateless session bean.<br/> Attributes:<br/> * name - Used to specify name of the session bean. <br/> * mappedName - Used to specify the JNDI name of the session bean.<br/> * description - Used to provide description of the session bean.   | [Documentation](http://docs.oracle.com/javaee/6/api/javax/ejb/Stateless.html)  |
|@Stateful   |Specifies that a given ejb class is a stateful session bean.<br/>Attributes<br/>name - Used to specify name of the session bean.<br/>mappedName - Used to specify the JNDI name of the session bean.<br/>description - Used to provide description of the session bean.   | [Documentation](http://docs.oracle.com/javaee/6/api/javax/ejb/Stateful.html)  |
| @EJB  |Used to specify or inject a dependency as ejb instance into another ejb.<br/>Attributes<br/>name - Used to specify name which will be used to locate the referenced bean in environment.<br/>beanInterface - Used to specify the interface type of the referenced bean.<br/>beanName - Used to provide name of the referenced bean.<br/>mappedName - Used to specify the JNDI name of the referenced bean.<br/>description - Used to provide description of the referenced bean.   | [Documentation](http://docs.oracle.com/javaee/6/api/javax/ejb/EJB.html)|