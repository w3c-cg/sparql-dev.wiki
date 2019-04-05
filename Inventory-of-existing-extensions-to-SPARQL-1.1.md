# An inventory of existing extensions

* [Eclipse RDF4J](Inventory-of-existing-extensions-to-SPARQL-1.1#eclipse-rdf4j)
* [Apache Jena](Inventory-of-existing-extensions-to-SPARQL-1.1#apache-jena)
* [GraphDB](Inventory-of-existing-extensions-to-SPARQL-1.1#graphdb)

## Eclipse RDF4J

### less strict datatype restrictions in comparison operators

Example:

    FILTER("1999"^^xsd:gYear < "2009-01-01T20:20:20Z"^^xsd:dateTime) => true (strict semantics is type error)

### extended mathematics operations on date/time/duration datatypes

Examples:

    "2013-11"^^xsd:gYearMonth + "P1Y1M"^^xsd:yearMonthDuration => "P2Y1M"^^xsd:yearMonthDuration
    "12"^^xsd:Integer * "P1Y"^^:xsd:yearMonthDuration => "P12Y"^^xsd:yearMonthDuration

### GeoSPARQL operators

See GeSPARQL specs

### full-text search extensions

Example:

    ?subj search:matches [
              search:query "search terms...";
              search:property my:property;
              search:score ?score;
              search:snippet ?snippet ] .

## Apache Jena

#### XSD Datatypes

Jena provides the functions from "[XPath and XQuery Functions and Operators 3.1](https://www.w3.org/TR/xpath-functions-31/)" for the atomic (so not sequences), non-XML-related datatypes expect for the picture string formatting operations (no contribution and no requests so far). It does provide a "afn:sprintf" with the more programmer-centric formatting strings.

### Property Functions

Example:

    ?segment apf:strSplit (?s ", ")

This is covered by [issue 6](https://github.com/w3c/sparql-12/issues/6).

The list syntax is reused to become multiple arguments/results for the operation.

### CONSTRUCT quads

https://jena.apache.org/documentation/query/construct-quad.html

    CONSTRUCT {
        GRAPH :g { ?s :p ?o }
        :s ?p :o
    } WHERE {  ... }

### Generate JSON

https://jena.apache.org/documentation/query/generate-json-from-sparql.html

    JSON {
      "author": ?author, 
      "title": ?title 
    } WHERE { ... }

### Dynamic function call

    BIND(CALL(?x, ?y) AS ?z)

See [issue #20](https://github.com/w3c/sparql-12/issues/20)

### Statistics Aggregators

`STDEV`, `STDEV_SAMP`, `STDEV_POP`, `VARIANCE`, `VAR_SAMP`, `VAR_POP` following the SQL operations.

## GraphDB

[GraphDB documentation](http://graphdb.ontotext.com/documentation/enterprise/)

### Enterprise Connectors

[Connectors](http://graphdb.ontotext.com/documentation/enterprise/connectors.html) to Lucene, SOLR, Elastic that implement FTS, sorting, limit/offset, snippet extraction (hit highlighting), facets (including hierarchical), aggregations, sub-aggregations

### Mongo Connector

[GraphDB-Mongo Integration](http://graphdb.ontotext.com/documentation/standard/integrating-graphdb-with-mongodb.html) so you can store voluminous JSON in Mongo, and take only relevant parts of them as JSON-LD to GraphDB.

### Reasoning Control

Builtin graphs `onto:implicit` and `onto:explicit` return only inferred/explicit triples respectively. This is similar to SPARQL Entailment regimes but not compatible.
[Delete optimization](http://graphdb.ontotext.com/documentation/enterprise/delete-optimisations.html): inferred triples without support are retracted (no full re-infer is needed). Predicate `onto:schemaTransaction` is used to mark axiomatic (T-Box) triples to make this process more efficient.
[sameAs optimization](http://graphdb.ontotext.com/documentation/enterprise/sameas-optimisation.html): sameAs-equivalent URLs are treated as a cluster, and combinatorial triple expansion is avoided. Graph `onto:disable-sameAs` controls whether such triples should be returned in result sets (whether the clustered URLs should be enumerated).

### Explain Plan

[Explain Plan](http://graphdb.ontotext.com/documentation/enterprise/explain-plan.html): Graph `onto:explain` returns a query plan, instead of actually executing the query

### Semantic Similarity

[Semantic similarity searches](http://graphdb.ontotext.com/documentation/enterprise/semantic-similarity-searches.html) based on text and graph (predication) vector embedding (distributional semantics)

