Welcome to the maven-miner wiki!

Maven miner is a set of java tools aiming at, programmatically, resolving all Maven dependencies hosted in the Maven central repository, then, storing them into a graph database.

In order to get your hands on, we provide you with a set toy example, in a form of a maven dependency graph sample with more than 30k artifacts. The objective of this wiki is to give you a flavor of how this tool and dataset can be exploited. 

## Schema
We rely on a simple schema to represent the maven dependency graph. Artifacts are represented using neo4j nodes. Every node holds common information about Maven artifacts, namely, the *groupId*, *artifactId*, *version*, *packaging*, and *last_modified*, which refers to the artifact deployment date. In addition, to be able to identify nodes uniquely, we use the property *coordinates* (groupId:artifact:version). Finally, *exception* nodes capture all the raised exceptions while resolving a given artifact. The relationship type "**RAISES**" had a property *count*, to indicate how many times an exception was raised. The "**NEXT**" relationship id used to refer to next version. Note this relationship is resolved only on the standalone version.

![alt text](https://github.com/diverse-project/maven-miner/blob/master/images/schema.png)


This wiki is organized in two part: 

1. [Generating graph dataset sample](https://github.com/diverse-project/maven-miner/wiki/Generating-a-sample-Maven-dependency-graph)
2. [Exploiting the data and running simple queries](https://github.com/diverse-project/maven-miner/wiki/Exploiting-the-data-and-running-simple-queries)
