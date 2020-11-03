Data can be collected from Wikidata both by api calls and SPARQL queries over wikidata.org. 

# SPARQL Queries

In SPARQL the queries are formed by using ID's and prefixes. For example, to obtain the entries which are "instance(s) of" "disease" we use the entity's ID for disease that is "Q12136" and the entity prefix "wd" combined with ID for "instance of" that is P31 and the property prefix "wdt".

`SELECT ?item ?itemLabel `

`    WHERE `

`    {`

`          ?item wdt:P31 wd:Q12136.`

`          SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }`

`    }`

This query return each entry in database which is a disease. Instead of using wikidata's interface, queries can be sent over API's as well. For query the above, the following URL will return the same response in Json format.

`https://query.wikidata.org/sparql?format=json&query=%23Diseases%0ASELECT%20%3Fitem%20%3FitemLabel%20%0AWHERE%20%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ12136.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22.%20%7D%0A%7D`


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

# API CALLS

Data can be obtained from API calls as well. Detailed responses can on entries can be accessed.
## Sample API Calls:

* **Searching With A Title:**

If the entity's id is not known, the title can be searched by the following API. A problem here is that if you do not use the exact title of the entry, you cannot get a meaningful response. In such cases, it is useful to set the "normalize" parameter to True. 

`https://www.wikidata.org/w/api.php?action=wbgetentities&sites=enwiki&format=json&titles=covid&languages=en&normalize=True`

In the response, list of id's are at ["entities"]. Description, aliases, claims and sitelinks can also be found in the response. To filter among these, "props" parameter can be used. 

Another api for similar purpose is:

`https://www.wikidata.org/w/api.php?action=wbsearchentities&format=json&search=covid&language=en`

In the response related titles are returned as a list with minimal detail. 

## Some Useful Websites

* Get Entity Feature: https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities
* Wikidata Property List: https://www.wikidata.org/wiki/Q18616576
* Prefixes: https://en.wikibooks.org/wiki/SPARQL/Prefixes
* Query Manual: https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual
* SPARQL Tutorial: https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial