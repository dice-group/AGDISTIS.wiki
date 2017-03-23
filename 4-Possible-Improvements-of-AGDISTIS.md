## Michaels + Ricardos ideas - ALL DONE
 * use NER-Tagger to predefine classes used for domain fitting
    * person names should match exactly (watch out for second names)
    * give persons there first names also as surface form
         (Michelle Obama example.)
    * places?
 * Label preprocessing (introduce several label variants for one mentioning instead of operating on one, add score to them maybe)
    * lemmatising
    * treat abbreviations separately
 * Candidate detection
    * incooperate entity scores e.g. prominence too lower the number of candidates and speed up the process
 * Index
    * index entities with brackets once with and once without brackets


## Ricardos Ideas
 * multilingual : all surface forms (of all languages) concatenated to the english entities and the standard agdistis. Before, put all DBpedia graphs over each other and collapse them - DONE
 * add ideas from TAGME TO WAT Paper - MISSING
 * java garbage collection mössenböck 2014 - MISSING
 * add machine learning to AGDISTIS on a sample of benchmark texts instead of empirically designing - MISSING
 * use different string similarities - DONE PARTIALLY 
 * build a benchmark on two domain different corpora (medicine, music?) - MISSING
 * get chinese texts and transform them to NIF corpus for benchmarking - DONE PARTIALLY
 * use Multi-objective learning of hybrid classifiers - Rok Piltaver, Mitja Luštrek, Jernej Zupančič, Sašo Džeroski, and Matjaž Gams to explain results in FOX and AGDISTIS - MISSING

## Axels Ideas
 * mögliche Erweiterung von Agdistis: Man kann den Links Gewichte geben (more frequent = smaller weight) - DONE
 * initial statt 1/n HITS score -> prominence der knoten bzw graph summary and die edges - DONE
 * oder abschließend noch den score mit der prominence multiplizieren - MISSING