## Git and GitHub - Version Control System
### What is Version Control?
Version control systems are to ease the way of managing a project with a software team. It is a software tool to keep the code written by the software team together and organized. It allows to log the each modification made by anyone. In VCS, there are points to which you can rollback should any mistake is done.

### Benefits
* Rollback is one of the many benefits of VCS. You can get back to previous code files as well as you can get back to an entire state of the project. 
* Comparing works/files prepared by the team members is another help of VCS.
* Modifications are logged. So, with each log, who edited/submitted code or file can be seen.
* Branching feature allows developers to work with different features. So, while some developers can work on a different topic (like adding a feature considered as beneficial) rather than the main focus of the project, some others can go on with the expected progress. 
* Merging feature allows developers to merge the branches. So, features that are seperated from the main focus (master) can be merged in the next phases of project. Features can also merge with each other, not just with the master branch.

## WikiData

### What is WikiData?
WikiData is a knowledge base system for both humans and machines. It offers human readable data as well as structured data for machines. It is actually the digital form of encyclopedias and dictionaries, and it is reachable from any device with internet connection. 

As the main focus of this Wiki is to examine a structered form of WikiData, below is an example of SPARQL query used by WikiData. 

`#Cats`  

`SELECT ?item ?itemLabel `  

`WHERE `

`{`
 
  `?item wdt:P31 wd:Q146.`

  `SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }`

`}`

SPARQL uses RDF query language which uses triple patterns (conjuctions, disconjuctions and optional pattern) at its base to query over the data. In the example above the line `?item wdt:P31 wd:Q146.` is the example of this triple pattern. In this line of code, for WikiData structered data, `?item` is a property, `wdt:P31` is an item and `wd:Q146` is a value, and this line always ends with a full stop (.).

Additional information is under the link below.

https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/Wikidata_Query_Help