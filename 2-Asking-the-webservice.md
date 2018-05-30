We deployed AGDISTIS as a RESTful service reachable via the following command:

```shell
curl --data-urlencode "text='The <entity>University of Leipzig</entity> in <entity>Barack Obama</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8113/AGDISTIS
```

or if you want to use a larger text file:

```shell
curl --data-urlencode "text@test.txt" -d type=agdistis http://akswnc9.informatik.uni-leipzig.de:8113/AGDISTIS
```
**Please note that every entity you need disambiguated must be recognized beforehand since AGDISTIS is only a entity linker**

There are also multilingual endpoints due to the MAG extension:

English (EN)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8113/AGDISTIS
```
German (DE)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8114/AGDISTIS
```
Spanish (ES)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8115/AGDISTIS
```
French (FR)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8116/AGDISTIS
```
Italian (IT)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8117/AGDISTIS
```
Japanese (JA)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8118/AGDISTIS
```
Dutch (NL)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8119/AGDISTIS
```
Portuguese (PT)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8220/AGDISTIS
```
Chinese (ZH)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://139.18.2.164:8080/AGDISTIS_ZH
```
English Wikidata (EN)
```shell
curl --data-urlencode "text='<entity>Barack Obama</entity> is in <entity>Leipzig</entity>.'" -d type='agdistis' http://akswnc9.informatik.uni-leipzig.de:8221/AGDISTIS
```
### Disclaimer

The deployed webservice does not reflect the optimal parametrization of AGDISTIS as published.