[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1489120.svg)](https://doi.org/10.5281/zenodo.1489120)
# Location
A dependency graph of the Maven Central (snapshot September 6, 2018) is publicly available on [Zenodo]( 0000-0003-0541-6411) under a [Creative Commons Attribution Share-Alike 4.0](https://creativecommons.org/licenses/by-sa/4.0/) License.
# Content
To your convenience, the dataset comes in 3 different formats, CSV, raw Neo4j database, and a ready to use docker image. The corresponding format is indicated in the name of the file.
# Usage
Users may choose among one of the proposed formats to suiting their convenience. While the CSV format can be used in different data analysis environments (e.g. R or Python), the remaining two formats are intended for use in a Neo4j environment. Below we show some usage examples.

## Maven-data.csv

The tar archive contains three CSV files:
- **release_all.csv** contains three columns, (i) *coordinates*, (ii) *packaging*, and (iii) *release*.
- **links_all.csv** contains three columns too, (i) *source*  and (ii) *target* the end nodes of the dependency relationship. It also contains (iii) the *scope* of the dependency.
- **next_all.csv** contains two columns (i) *source* and *target* end nodes of versions' precedence.

An example on how to use these CSV files in R to perform some descriptive statistics can be found [here](https://github.com/cesarsotovalero/maven-miner-experiments/blob/master/main.Rmd).

## Maven-data-docker

The tar archive contains a compressed and custom Neo4j Docker image shipping the entire dataset, together with a procedures plugin simplifying the expression of common queries. A complete list of the available procedures can be found [here](https://github.com/diverse-project/maven-miner/wiki/Maven-Miner-Procedures).

To load the Docker image into your computer, please use the following command. Make sure to execute this command in the same folder where the archive file exists.
```
$ docker load --input maven-data.docker.tar
```

You can run the Docker image using the command below

```
$ docker run -d \
	--hostname maven-data \
	--name maven-data \
  --publish=7474:7474 --publish=7687:7687 \
  --env=NEO4J_AUTH=none \
  amineben/miner-data:miner-0.3.1
```

Few seconds after running the command, the Neo4j server instance should be available in [http://localhost:7474/](http://localhost:7474/). to check is everything is up and Running, execute the following simple query

```
MATCH (n:Artifact) RETURN
```

## Maven-data-raw 


:warning: This file is intended to be used by people who already have an install of neo4j up and running.


This archive file contains the entire dataset in a Neo4j compatible format.
After decompressing the file, you should place the resulting in the Neo4j server database folder. Detailed steps on how to do so can be found [here](https://github.com/diverse-project/maven-miner/wiki/Exploiting-the-data-and-running-simple-queries).
