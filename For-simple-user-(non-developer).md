All the required jar file can be found here <https://github.com/rveTahina/exportIntoKml/tree/master/repastcity3/Libraries> , including JAK and JAXB jar files.

- Download jar file of the JAK <http://mvnrepository.com/artifact/de.micromata.jak/JavaAPIforKml/2.2.0> 
- Download and intall JAXB (required) <https://jaxb.java.net/2.0.5/>
    - java -jar JAXBS_XXXXXXX.jar
    - add JAXB_HOME to the environment variables and the path
    - copy the following JAXB jar files to JAVA_HOME/lib/ext : 
         - activation.jar
         - jaxb-api.jar
         - jaxb-impl.jar
         - jsr173_1.0_api.jar
- Add RepastCity3Export.jar and the JAK jar into \lib folder. Then add them to the Java build path (right click > properties > Java Build Path > add JARs )
- Add the following line to the \repastcity3.rs\scenario.xml file
<model.initializer class="RepastCityExport.MyInitializer" />