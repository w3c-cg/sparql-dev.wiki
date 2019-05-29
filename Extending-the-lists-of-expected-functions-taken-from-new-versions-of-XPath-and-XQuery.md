The new functions in [XPath 3.1](https://www.w3.org/TR/xpath-functions/) 
The issues in our issue tracker [55](https://github.com/w3c/sparql-12/issues/55) and [32](https://github.com/w3c/sparql-12/issues/32)

| Function      | Sparql 1.1    | Candidate ?   |
| ------------- | ------------- | ------------- |
| [fn:node-name](https://www.w3.org/TR/xpath-functions/#func-node-name)  | x   |NO: nodes are not a relevant concept |
| [fn:func-nilled](https://www.w3.org/TR/xpath-functions/#func-nilled) | x   | NO: closed is just a UNDEF value |
| [fn:func-string](https://www.w3.org/TR/xpath-functions/#func-string) | STR? | NO: STR is the appropriate adaptation |
| [fn:data](https://www.w3.org/TR/xpath-functions/#func-data) | x | NO: does not seem to apply |
| [fn:base-uri](https://www.w3.org/TR/xpath-functions/#func-data) | x | NO: While there is a BASE in the query string there is no BASE concept for a Triple Store |
| [fn:document-uri](https://www.w3.org/TR/xpath-functions/#func-document-uri)| X | NO: |
