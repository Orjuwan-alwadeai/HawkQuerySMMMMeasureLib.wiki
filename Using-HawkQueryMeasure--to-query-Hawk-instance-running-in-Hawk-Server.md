1.	Download [HawkQueryMeasure.zip](https://github.com/Orjuwan-alwadeai/HawkQuerySMMMMeasureLib/files/1240413/HawkQueryMeasure.zip)

2.	Edit MeasureMetadata.xml ‘scopeProperties’ section to include required information to execute query
(scopeProperties can also be edited using the web interface provided by Measure platform see XXXX)


![](images/measureDataLocation.png)

The following table lists the scope properties that are needed for HawkQueryMeasure:

|Scope Property Name| Type| Optional/Required| Description| Default value|
|-------------------|-----|------------------|------------|--------------|
|“serverUrl“| STRING| Required| Server URL| None (null)|
|“username“| STRING| Optional| Server username| None (null)|
|“password“| STRING| Optional| Server password| None (null)|
|“instanceName“| STRING| Required| The name of the Hawk instance.| None (null)|
|“queryLanguage“| STRING| Optional| The name of the query language used (e.g. EOL, OCL).| "org.hawk.epsilon.emc.EOLQueryEngine"|
|“Query“| STRING| Required| The query to be executed.| None (null)|
|“defaultNames“| STRING| Optional| The default namespaces to be used to resolve ambiguous unqualified types.| None (null)|
|“filePatterns“| STRING| Optional| The file patterns for the query (e.g. *.uml).| None (null)|
|“includeAttributes“| STRING| Optional| Whether to include attributes (true) or not (false) in model element results.| “true”|
|“includeContained“| STRING| Optional| Whether to include all the child elements of the model element results (true) or not (false).| “true”|
|“includeDerived“| STRING| Optional| Whether to include derived attributes (true) or not (false) in model element results.| “true”|
|“includeNodeIDs“| STRING| Optional| Whether to include node IDs (true) or not (false) in model element results.| “false”|
|“includeReferences“| STRING| Optional| Whether to include references (true) or not (false) in model element results.| “true”|
|“repository“| STRING| Optional| The repository for the query (or * for all repositories).| None (null)|


3.	Deploy the measure to the Measure platform. 

* Open Measure Platform: [http://194.2.241.244/measure/#/measure](http://194.2.241.244/measure/#/measure)

* On Measure > Measures Catalogue, deploy Measure by clicking ![](images/deployicon.png)

![](images/deployMeasure.png)
