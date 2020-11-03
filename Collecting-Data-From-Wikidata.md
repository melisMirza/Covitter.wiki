## Meanings Of Prefixes

* wd: <http://www.wikidata.org/entity/>

* wds: <http://www.wikidata.org/entity/statement/>

* wdv: <http://www.wikidata.org/value/>

* wdt: <http://www.wikidata.org/prop/direct/>

* wikibase: <http://wikiba.se/ontology#>

* p: <http://www.wikidata.org/prop/>

* ps: <http://www.wikidata.org/prop/statement/>

* pq: <http://www.wikidata.org/prop/qualifier/>

* rdfs: <http://www.w3.org/2000/01/rdf-schema#>

* bd: <http://www.bigdata.com/rdf#>


## Sample API Calls:

* **Searching With A Title:**

If the entity's id is not known, the title can be searched by the following API. A problem here is that if you do not use the exact title of the entry, you cannot get a meaningful response. In such cases, it is useful to set the "normalize" parameter to True. 

`https://www.wikidata.org/w/api.php?action=wbgetentities&sites=enwiki&format=json&titles=covid&languages=en&normalize=True`

In the response, list of id's are at ["entities"]. Description, aliases, claims and sitelinks can also be found in the response. To filter among these, "props" parameter can be used. 

Another api for similar purpose is:

`https://www.wikidata.org/w/api.php?action=wbsearchentities&format=json&search=covid&language=en`

In the response related titles are returned as a list with minimal detail. 

## Some Useful Websites

* https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities