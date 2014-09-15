## Running the webservice on your own

### Get the knowledge base
The important data for runnning AGDISTIS is stored in a Lucene 4.5.1 Index.

An index comprising needed data to link to DBpedia can be found <a href="http://139.18.2.164/rusbeck/agdistis/indexdbpedia_en.7z">here</a>.

### Run your own webservice

1) Download the english DBpedia index from <a href="http://139.18.2.164/rusbeck/agdistis/indexdbpedia_en.7z">here</a> and decompress it.

2) Edit the config/agdistis.properties file according to your settings.

3) For running AGDISTIS on your machine go to the root directory of AGDISTIS and execute

```shell
mvn tomcat:run 
```
Now a webservice is running on localhost:8080

### Running from source in Java

The easiest way of running AGDISTIS from source is to have a look at the Java Class [AGDISTISTest.java](https://github.com/AKSW/AGDISTIS/blob/master/src/test/java/AGDISTISTest.java).

### Create your own index

To create your own index you have to git clone AGDISTIS and additionally files for your ontology comprising rdf:type, rdfs:label and meaning full object properties. 

For example, download all files for a DBpedia 2014 index with this script
```shell
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/instance_types_en.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/mappingbased_properties_en.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/specific_mappingbased_properties_en.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/disambiguations_en.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/labels_en.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/redirects_transitive_en.ttl.bz2
```

and then run
```shell
mvn exec:java -Dexec.mainClass="org.aksw.agdistis.util.TripleIndexCreator"
```
