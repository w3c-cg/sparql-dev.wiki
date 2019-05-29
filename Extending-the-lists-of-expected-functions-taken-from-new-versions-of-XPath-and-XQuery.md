The new functions in [XPath 3.1](https://www.w3.org/TR/xpath-functions/) 
The issues in our issue tracker [55](https://github.com/w3c/sparql-12/issues/55) and [32](https://github.com/w3c/sparql-12/issues/32)

| Function      | Sparql 1.1    | Candidate ?   |
| ------------- | ------------- | ------------- |
| Accessors | ------------- | ------------- |
| [fn:node-name](https://www.w3.org/TR/xpath-functions/#func-node-name)  | x   |NO: nodes are not a relevant concept |
| [fn:func-nilled](https://www.w3.org/TR/xpath-functions/#func-nilled) | x   | NO: closed is just a UNDEF value |
| [fn:func-string](https://www.w3.org/TR/xpath-functions/#func-string) | STR? | NO: STR is the appropriate adaptation |
| [fn:data](https://www.w3.org/TR/xpath-functions/#func-data) | x | NO: does not seem to apply |
| [fn:base-uri](https://www.w3.org/TR/xpath-functions/#func-data) | x | NO: While there is a BASE in the query string there is no BASE concept for a Triple Store |
| [fn:document-uri](https://www.w3.org/TR/xpath-functions/#func-document-uri)| X | NO: |
| ERROR | ------------- | ------------- |
| [fn:error](https://www.w3.org/TR/xpath-functions/#func-error) |
|  [fn:trace](https://www.w3.org/TR/xpath-functions/#func-trace)             |            
| [Arithmetic operators on numeric values ](https://www.w3.org/TR/xpath-functions/#op.numeric) | ------------- | ------------- |
| [op:numeric-add](https://www.w3.org/TR/xpath-functions/#func-numeric-add) |
| [op:numeric-subtract](https://www.w3.org/TR/xpath-functions/#func-numeric-subtract) |
| [op:numeric-multiply](https://www.w3.org/TR/xpath-functions/#func-numeric-multiply) |
| [op:numeric-divide](https://www.w3.org/TR/xpath-functions/#func-divide) |
| [op:numeric-integer-divide](https://www.w3.org/TR/xpath-functions/#func-integer-divide) |
| [op:numeric-mod](https://www.w3.org/TR/xpath-functions/#func-numeric-mod) |
| [op:numeric-unary-plus](https://www.w3.org/TR/xpath-functions/#func-numeric-unary-plus) |
| [op:numeric-unary-minus](https://www.w3.org/TR/xpath-functions/#func-numeric-minus) |