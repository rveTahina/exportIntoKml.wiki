The source files can be found here : <https://github.com/rveTahina/exportIntoKml/tree/master/repastcity3/src/RepastCityExport>

There are 6 java classes:

- **mainExport.java**
- **Export.java** : contains different methods for the creation of basic features such as polygons, point, placemark and icon 
- **MyAgentListener.java** : Pick up agent position and time
- **exportAgent.java** (extends Export)
- **ExportSimulation.java** (extends exportAgent) : responsible for the export of the agents path (set of coordinates) as a function of time
- **MyInitializer.java** (implements ModelInitializer) : Listen to any run-related events such as started, stopped, paused ...
