This page is under construction
## Index data
Index created from: `https://dumps.wikimedia.org/wikidatawiki/entities`

- RDF dump of all item labels, descriptions, and aliases in all languages:
 `https://dumps.wikimedia.org/wikidatawiki/entities/latest-all.ttl.gz`

## Disclaimer: 
 
The dumps differ substantially from the online version. The predicates, in the dumps, are assigned as entities then it may affect the results of a disambiguation process due to wikidata's topology. 

## Get the data and run 
Get the data via: `wget http://hobbitdata.informatik.uni-leipzig.de/agdistis/wikidata/index_wikidata_en.zip`

And change your agdistis.properties like follows.
In the end run via:

`mvn clean package tomcat:run -DskipTests`

```
index=index_wikidata_en
index2=index_bycontext

#used to prune edges
nodeType=http://www.wikidata.org/entity/
edgeType=http://www.wikidata.org/entity/
baseURI =http://www.wikidata.org
#SPARQL endpoint to retrieve domain and range information
endpoint=https://query.wikidata.org/
#this is the trigram distance between words, default = 3
ngramDistance=3
#exploration depth of semantic disambiguation graph
maxDepth=2
#threshold for cutting of similar strings
threshholdTrigram=0.87
#heuristicExpansionOn explains whether simple coocurence resolution is done or not, e.g., Barack => Barack Obama if both are in the same text
heuristicExpansionOn=true
#list of entity domains and corporationAffixes
whiteList=/config/whiteList.txt
corporationAffixes=/config/corporationAffixes.txt

#Active popularity
popularity=false

#Choose an graph-based algorithm "hits" or "pagerank"
algorithm=hits

#Enable search by context
context=false

#Enable search by acronym
acronym=false

#Enable to find common entities
commonEntities=true

# IMPORTANT for creating an own index

folderWithTTLFiles=/Users/diegomoussallem/Desktop/AGDISTIS-WIKIDATA/wikidata/
surfaceFormTSV=
```

You can test your running AGDISTIS via:

```
curl --data-urlencode "text='<entity>Barack Obama</entity>.'" -d type='agdistis' http://localhost:8080/AGDISTIS
```