#Paracica 2

##Definicion de un Arquetipo de Certificatic

Sin lugar a dudas fue un tremendo esfuerzo lograr un arquetipo en la [practica1] lo que nos hace desear una forma de este esfuerzo se automatice en un prototipo "personalizado" y solo ajustemos los cambios dependencias particulares en el resto de nuestras practicas.

La respuesta es SI!!, para eso nos ayudaremos de maven, que entre sus muchas caracteristicas esta la de definir nuestros propios arquetipos

Nos movemos al directorio donde tenemos nuestra practica1. y ahi con linea de comando corremos:

     mvn archetype:create-from-project -Darchetype.filteredExtensions=java

Luego nos movemos a la carpeta target que tiene la estructura de este arquetipo

    cd target/generated-sources/archetype/
    mvn install

Listo, movamonos a cualquier otra carpeta para probarlo

    mvn archetype:generate -DarchetypeCatalog=local

Nos da las opciones que podemos tomar de nuestro repositorio

    [INFO] No archetype defined. Using maven-archetype-quickstart (org.apache.maven.archetypes:maven-archetype-quickstart:1.0)
    Choose archetype:
    1: local -> com.certificatic.practicas:practica1-ejb-archetype (practica1-ejb-archetype)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): :

Damos en opcion 1:

    Define value for property 'groupId': : com.certificatic.practicas
    Define value for property 'artifactId': : practica2-ejb
    Define value for property 'version':  1.0-SNAPSHOT: :
    Define value for property 'package':  com.certificatic.practicas: :
    Confirm properties configuration:
    groupId: com.certificatic.practicas
    artifactId: practica2-ejb
    version: 1.0-SNAPSHOT
    package: com.certificatic.practicas.practica2
    Y: :