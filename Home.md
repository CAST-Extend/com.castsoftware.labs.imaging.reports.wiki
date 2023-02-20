Welcome to the com.castsoftware.labs.imaging.reports wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension executes the cypher queries and generates the excel reports.
Use this extension as an batch interface to execute bulk cypher queries at once.
Cypher queries can be for Data extraction from Neo4j Database or updating neo4j database.

<a name="situation"></a>
# In what situation should you install this extension?
Do not install the extension. Instead, adapt the Run.bat file and execute it from the command line window.

Use Cases of Extension:
- 
Instead of executing the cypher queries in neo4j web GUI, use this extension for executing cypher queries in bulk.
Cypher queries can be for extracting data or modifying neo4j database.

Using this extension, Generate the user friendly excel reports for the imaging cypher queries in bulk or execute set of update queries.
You have to create an file with .xlsx file extension and specify the cypher query in the file.
Extension will then process the query. If query is data extraction, an output file with .xlsx will be generated.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

Not applicable

<a name="supporteddbms"></a>
# Supported DBMS servers

Not applicable

<a name="configuration"></a>
# Configuration instructions

1. Adapt the Run.bat file in the extension folder for the following parameters.

	**FOLDER **- extension folder.

2. Adapt the apptoapp.yml in "configuration" folder in the extension for the following parameter.

	Section name: **neo4j**
	Update neo4j configuration values. Default URL is bolt://localhost:7687 unless port is customised or this tool is being executed for a imaging deployed on remote machine.
	
	Section name: **postgres**
	This is not required at the moment.
	
	Section name: **logging**
	Update the log folder name.
	
	Section name: **Report Details**
	Update "**Report Path**" value where the excel reports needs to be generated. This is the folder where output report will be generated.
	Update "**Report Template Path**" value where the input excel file which contains the cypher queries to be executed.

	Section name: **Data Load**
	Update "**CSV Path**" value where the CSV files needs to be uploaded into imaging. Files from this folder will be copied to neo4j data import folder.
	Update "**Imaging Program Data Folder**" - this refers to Program data Imaging folder.
	
	Input template should contains "**Tab**" and "**Query**" columns.
	"Tab" indicates the worksheet name in the generated report.
	"Query" indicates the cypher query to be executed.

You can use this tool to execute multiple cypher queries and generate single excel report with different worksheets.
In case, different excel reports are to be generated, place the cypher quries in the different excels in the folder "Report Template Path".

### Sample Cypher Query Details:
![folder](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.imaging.reports/main/Cypher%20query%20details.JPG)
	
<a name="operation"></a>
# Operation instructions

Adapt th "Run.bat" and execute it.

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Not applicable.

<a name="analysis"></a>
## Analysis processing
Not applicable.

## Checks to be performed upon analysis

Not applicable.

<a name="expect"></a>
# What results can you expect?

Excel report will be generated in "**Report Path**" folder.

## List of custom objects
None

## List of links between custom objects
None

<a name="graphical"></a>
## Sample graphical view
![Report](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.imaging.reports/main/Output%20report%20template1.jpg)

### Report folder:
![folder](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.imaging.reports/main/report_folder.JPG)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements
None

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast labs Community.
