# WikiData
[WikiData](https://www.wikidata.org/wiki/Wikidata:Main_Page) is "the free knowledge base with 58,917,478 data items that anyone can edit." It is closely coupled with [WikiPedia](https://www.wikipedia.org/), but takes an interesting approach of doing a first formal (RDF) approximation of the WikiPedia content and then draws on crowd sourcing to solidify and flesh out the formal content.   WikiData, in particular, has several interesting features that may be leverageable in our context including:

   * A reasonably simple editing idiom
   * A SPARQL interface
   * Software can be cloned and used to create your own WikiData service   
   * Software can be cloned and *federated* with other WikiData instances 
   * Localized knowledge models that can be used to validate content using ShEx

## Links and references
* [WikiData SPARQL Query Service](https://query.wikidata.org/) as an example, [this query](https://w.wiki/6$y) selects the names of everyone with an unknown place of birth (wdt:P19), as represented by a blank node object. Note that you can hover over the predicates in the query to get the description.