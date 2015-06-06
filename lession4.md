##Acceso a los EJB (Interfaces)

Todo session ejb tiene asociada una _interface_

###Acceso Remoto
Sera aquella interface que anotemos con **@Remote**

###Acceso Local
Sera aquella interface que anotemos con **@Local**

###Sin interface **@LocalBean** sobre la clase misma
Serán públicos aquellos métodos public y solo estaran disponibles dentro del mismo modulo
  

##Reglas y características de las interfaces

* LocalEste tipo de acceso se utiliza cuando queremos consumirlos en la misma aplicación es decir, lo puede consumir un servlet u otro ejb.

* Se pueden combinar el local con el remote.

* En la version 3.1 se puede utilizar la **local-no-interface**
