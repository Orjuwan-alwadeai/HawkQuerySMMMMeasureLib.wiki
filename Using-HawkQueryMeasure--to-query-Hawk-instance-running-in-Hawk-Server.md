#### 1.	Download [HawkQueryMeasure.zip](https://github.com/Orjuwan-alwadeai/HawkQuerySMMMMeasureLib/files/1240413/HawkQueryMeasure.zip)

#### 2.	Edit MeasureMetadata.xml ‘scopeProperties’ section to include required information to execute query
(scopeProperties can also be edited using the web interface provided by Measure platform to [edit Measure Instance](images/editMeasureInstance.png))

![MeasureMetadata.xl](images/measureDataLocation.png)

The following table lists the scope properties that are needed for HawkQueryMeasure:

|Scope Property Name| Type| Optional / Required| Default value | Description |
|-------------------|-----|------------------|---------------|-------------|
|“serverUrl“| STRING| Required| None (null)| Server URL| 
|“username“| STRING| Optional| None (null)| Server username| 
|“password“| STRING| Optional| None (null)| Server password|
|“instanceName“| STRING| Required| None (null)| The name of the Hawk instance.|
|“queryLanguage“| STRING| Optional| | The name of the query language used (e.g. EOL, OCL).|
|“Query“| STRING| Required| None (null)| The query to be executed.|
|“defaultNames“| STRING| Optional| None (null) | The default namespaces to be used to resolve ambiguous unqualified types.|
|“filePatterns“| STRING| Optional| None (null) | The file patterns for the query (e.g. *.uml).|
|“includeAttributes“| STRING| Optional| “true” | Whether to include attributes (true) or not (false) in model element results.|
|“includeContained“| STRING| Optional| “true”| Whether to include all the child elements of the model element results (true) or not (false).|
|“includeDerived“| STRING| Optional| “true”| Whether to include derived attributes (true) or not (false) in model element results.|
|“includeNodeIDs“| STRING| Optional| “false”| Whether to include node IDs (true) or not (false) in model element results.|
|“includeReferences“| STRING| Optional| “true”| Whether to include references (true) or not (false) in model element results.|
|“repository“| STRING| Optional|  None (null)|The repository for the query (or * for all repositories).|

#### 3.	Deploy the measure to the Measure platform. 

* Open Measure Platform: [http://194.2.241.244/measure/#/measure](http://194.2.241.244/measure/#/measure)

* On Measure > Measures Catalogue, deploy Measure by clicking ![](images/deployicon.png)

![](images/deployMeasure.png)

* Choose Measure package and click upload Measure
![](images/uploadMeasure.png)

#### 4.	Create an instance of the HawkQueryMeasure
*	On Measure > Measures Instance, choose project and click on the add icon
![](images/addMeasureInstance.png)
*	Choose HawkQueryMeasure from Base Measure drop-down menu
*	Fill/Edit Measure fields if needed
*	Define the Scheduling period of the measure (in ms)

![](images/editMeasureInstance.png)

*	Save measure instance

![](images/measureInstanceSaved.png)

#### 5.	Test the created measure instance using one of the following:
* Test the measure  ![](images/testicon.png) 
* Execute the measure once ![](images/execonceicon.png)
* Enable measure scheduling ![](images/scheduleicon.png) 

![](images/measureResult.png)

* You can also view Measurement execution results in Measure Log on Platform->Measure Collect

![](images/measurecollectmenu.png)

![Measure Logs Page](images/measureLogs.png)