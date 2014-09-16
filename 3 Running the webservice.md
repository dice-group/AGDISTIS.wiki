### Run your own webservice

1) Download AGDISTIS
```shell
git clone https://github.com/AKSW/AGDISTIS.git
```

2) The important data for runnning AGDISTIS on DBpedia is stored in a Lucene 4.4 Index. You should **download one of** the following indizes into you AGDISTIS clone:
```shell
cd AGDISTIS
wget http://139.18.2.164/rusbeck/agdistis/en/indexdbpedia_en_2014.7z
wget http://139.18.2.164/rusbeck/agdistis/de/indexdbpedia_de_2014.7z
wget http://139.18.2.164/rusbeck/agdistis/zh/zh_index_vDBpedia39.7z
```

3) Edit the config/agdistis.properties file according to your settings.

4) For running AGDISTIS on your machine go to the root directory of AGDISTIS and execute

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
or for German DBpedia:
```shell
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/instance_types_de.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/mappingbased_properties_de.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/specific_mappingbased_properties_de.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/disambiguations_de.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/labels_de.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/redirects_transitive_de.ttl.bz2
```
The chinese DBpedia version 2014 is incomplete as of 09/16/2014. Therefore, we provide the needed files on our server and some on the central DBpedia server. (disambiguations_zh.ttl, instance_types_zh.ttl is missing at all):
```shell
%wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/zh/instance_types_zh.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/zh/mappingbased_properties_zh.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/zh/specific_mappingbased_properties_zh.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/zh/labels_zh.ttl.bz2
wget http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/zh/redirects_transitive_zh.ttl.bz2
```

Afterwards you need to configure the config/agdistis.properties file according to your prefered knowledge base. Especially, configure those two lines:
```shell
folderWithTTLFiles=</Path/to/folder>
surfaceFormTSV=</Path/to/folder/surfaceforms/tsv/OPTIONAL>
```
and then run:
```shell
mvn exec:java -Dexec.mainClass="org.aksw.agdistis.util.TripleIndexCreator"
```

**If you have any issues, please let us know!**