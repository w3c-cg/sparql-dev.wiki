The new functions in [XPath 3.1](https://www.w3.org/TR/xpath-functions/) 
The issues in our issue tracker [55](https://github.com/w3c/sparql-12/issues/55) and [32](https://github.com/w3c/sparql-12/issues/32)

| Function      | SPARQL 1.1    | Candidate  | Note |
| ------------- | ------------- | ------------- |------------- |
| **[Accessors](https://www.w3.org/TR/xpath-functions/#accessors)** ||||
| [fn:node-name](https://www.w3.org/TR/xpath-functions/#func-node-name)  | x   |NO| nodes are not a relevant concept |
| [fn:func-nilled](https://www.w3.org/TR/xpath-functions/#func-nilled) | x   | NO|closed is just a `UNDEF` value |
| [fn:func-string](https://www.w3.org/TR/xpath-functions/#func-string) | [STR](https://www.w3.org/TR/sparql11-query/#func-str)? | NO| `STR` is the appropriate adaptation |
| [fn:data](https://www.w3.org/TR/xpath-functions/#func-data) | x | NO| does not seem to apply |
| [fn:base-uri](https://www.w3.org/TR/xpath-functions/#func-data) | x | NO| While there is a `BASE` in the query string there is no `BASE` concept for a Triple Store |
| [fn:document-uri](https://www.w3.org/TR/xpath-functions/#func-document-uri)| X | NO| |
| **[Errors and diagnostics](https://www.w3.org/TR/xpath-functions/#errors-and-diagnostics)** ||||
| [fn:error](https://www.w3.org/TR/xpath-functions/#func-error) |
|  [fn:trace](https://www.w3.org/TR/xpath-functions/#func-trace)             |
| **[Functions and operators on numerics](https://www.w3.org/TR/xpath-functions/#numeric-functions)** | | | |
| *[Arithmetic operators on numeric values](https://www.w3.org/TR/xpath-functions/#op.numeric)* | ------------- | ------------- |
| [op:numeric-add](https://www.w3.org/TR/xpath-functions/#func-numeric-add) | [A+B](https://www.w3.org/TR/sparql11-query/#ebv)
| [op:numeric-subtract](https://www.w3.org/TR/xpath-functions/#func-numeric-subtract) | [A-B](https://www.w3.org/TR/sparql11-query/#ebv)
| [op:numeric-multiply](https://www.w3.org/TR/xpath-functions/#func-numeric-multiply) | [A*B](https://www.w3.org/TR/sparql11-query/#ebv)
| [op:numeric-divide](https://www.w3.org/TR/xpath-functions/#func-divide) | [A/B](https://www.w3.org/TR/sparql11-query/#ebv) | |numeric; but xsd:decimal if both operands are xsd:integer|
| [op:numeric-integer-divide](https://www.w3.org/TR/xpath-functions/#func-integer-divide) |
| [op:numeric-mod](https://www.w3.org/TR/xpath-functions/#func-numeric-mod) | X | YES |
| [op:numeric-unary-plus](https://www.w3.org/TR/xpath-functions/#func-numeric-unary-plus) | [+A](https://www.w3.org/TR/sparql11-query/#ebv)
| [op:numeric-unary-minus](https://www.w3.org/TR/xpath-functions/#func-numeric-minus) | [-+](https://www.w3.org/TR/sparql11-query/#ebv)
| *[Comparison operators on numeric values](https://www.w3.org/TR/xpath-functions/#comp.numeric)*| ------------- | ------------- |
| [op:numeric-equal](https://www.w3.org/TR/xpath-functions/#func-numeric-equal)|
| [op:numeric-less-than](https://www.w3.org/TR/xpath-functions/#func-numeric-less-than)|
| [op:numeric-greater-than](https://www.w3.org/TR/xpath-functions/#func-numeric-greater-than)|
| *[Functions on numeric values](https://www.w3.org/TR/xpath-functions/#numeric-value-functions)*| ------------- | ------------- |
| [fn:abs](https://www.w3.org/TR/xpath-functions/#func-abs)|
| [fn:ceiling](https://www.w3.org/TR/xpath-functions/#func-ceiling)|
| [fn:floor](https://www.w3.org/TR/xpath-functions/#func-floor)|
| [fn:round](https://www.w3.org/TR/xpath-functions/#func-round)|
| [fn:round-half-to-even](https://www.w3.org/TR/xpath-functions/#func-round-half-to-even)|
| *[Parsing numbers values](https://www.w3.org/TR/xpath-functions/#parsing-numbers)*| ------------- | ------------- |
| [fn:number](https://www.w3.org/TR/xpath-functions/#func-number)|
| *[Formatting integers ](https://www.w3.org/TR/xpath-functions/#formatting-integers)*| ------------- | ------------- | | [fn:format-integer ](https://www.w3.org/TR/xpath-functions/#func-format-integer)|
| *[Formatting numbers](https://www.w3.org/TR/xpath-functions/#formatting-numbers)*| ------------- | ------------- | 
| [fn:format-number](https://www.w3.org/TR/xpath-functions/#func-format-number)|
| *[Trigonometric and exponential functions ](https://www.w3.org/TR/xpath-functions/#trigonometry)* |
| [math:pi](https://www.w3.org/TR/xpath-functions/#func-math-pi)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:PI)| [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:PI) |
| [math:exp](https://www.w3.org/TR/xpath-functions/#func-math-exp)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:exp)| [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:exp)  |
| [math:exp10](https://www.w3.org/TR/xpath-functions/#func-math-exp10)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:exp10) | [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:exp10) |
| [math:log](https://www.w3.org/TR/xpath-functions/#func-math-log)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:log) | [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:log) |
| [math:log10](https://www.w3.org/TR/xpath-functions/#func-math-log10)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:log10)| [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:log10) |
| [math:pow](https://www.w3.org/TR/xpath-functions/#func-math-pow)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:pow)| [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:pow) |
| [math:sqrt](https://www.w3.org/TR/xpath-functions/#func-math-sqrt)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:sqrt) |[See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:sqrt)|
| [math:sin](https://www.w3.org/TR/xpath-functions/#func-math-sin)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:sin)| [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:sin) |
| [math:cos](https://www.w3.org/TR/xpath-functions/#func-math-cos)| x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:cos) | [See proto spec](https://github.com/w3c/sparql-12/wiki/XPATH-math:sin) |

| [math:tan](https://www.w3.org/TR/xpath-functions/#func-math-tan)|x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:tan) |
| [math:asin](https://www.w3.org/TR/xpath-functions/#func-math-asin)|x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:asin) |
| [math:acos](https://www.w3.org/TR/xpath-functions/#func-math-acos)|x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:acos) |
| [math:atan](https://www.w3.org/TR/xpath-functions/#func-math-atan)|x | [YES](https://github.com/w3c/sparql-12/wiki/XPATH-math:atan) |
| [math:atan2](https://www.w3.org/TR/xpath-functions/#func-math-atan2)|
| *[Random Numbers](https://www.w3.org/TR/xpath-functions/#random-numbers)* |
| [fn:random-number-generator](https://www.w3.org/TR/xpath-functions/#func-random-number-generator) | | | |
| **[Functions on strings](https://www.w3.org/TR/xpath-functions/#string-functions)** |
| [fn:codepoints-to-string](https://www.w3.org/TR/xpath-functions/#func-codepoints-to-string) | | | |
| [fn:string-to-codepoints](https://www.w3.org/TR/xpath-functions/#func-string-to-codepoints) | | | |
| [fn:compare](https://www.w3.org/TR/xpath-functions/#func-compare) | | | |
| [fn:codepoint-equal](https://www.w3.org/TR/xpath-functions/#func-codepoint-equal) | | | |
| [fn:collation-key](https://www.w3.org/TR/xpath-functions/#func-collation-key) | | | |
| [fn:contains-token](https://www.w3.org/TR/xpath-functions/#func-contains-token) | | | |
| [fn:concat](https://www.w3.org/TR/xpath-functions/#func-concat) | [CONCAT](https://www.w3.org/TR/sparql11-query/#func-concat) | | |
| [fn:string-join](https://www.w3.org/TR/xpath-functions/#func-string-join) | [GROUP_CONCAT](https://www.w3.org/TR/sparql11-query/#defn_aggGroupConcat) | | Depends on multi return functions if this needs to be added elsewhere in some way.|
| [fn:substring](https://www.w3.org/TR/xpath-functions/#func-substring) | [SUBSTR](https://www.w3.org/TR/sparql11-query/#func-substr) | | |
| [fn:string-length](https://www.w3.org/TR/xpath-functions/#func-string-length) | [STRLEN](https://www.w3.org/TR/sparql11-query/#func-strlen) | | |
| [fn:normalize-space](https://www.w3.org/TR/xpath-functions/#func-normalize-space) | x | | |
| [fn:normalize-unicode](https://www.w3.org/TR/xpath-functions/#func-normalize-unicode) | x | | |
| [fn:upper-case](https://www.w3.org/TR/xpath-functions/#func-upper-case) | [UCASE](https://www.w3.org/TR/sparql11-query/#func-ucase) | | |
| [fn:lower-case](https://www.w3.org/TR/xpath-functions/#func-lower-case) | [LCASE](https://www.w3.org/TR/sparql11-query/#func-lcase) | | |
| [fn:translate](https://www.w3.org/TR/xpath-functions/#func-translate) | x | | |
| [fn:contains](https://www.w3.org/TR/xpath-functions/#func-contains) | [CONTAINS](https://www.w3.org/TR/sparql11-query/#func-contains) | | |
| [fn:starts-with](https://www.w3.org/TR/xpath-functions/#func-starts-with) | [STRSTARTS](https://www.w3.org/TR/sparql11-query/#func-strstarts) | | |
| [fn:ends-with](https://www.w3.org/TR/xpath-functions/#func-ends-with) | [STRENDS](https://www.w3.org/TR/sparql11-query/#func-strends) | | |
| [fn:substring-before](https://www.w3.org/TR/xpath-functions/#func-substring-before) | [STRBEFORE](https://www.w3.org/TR/sparql11-query/#func-strbefore) | | |
| [fn:substring-after](https://www.w3.org/TR/xpath-functions/#func-substring-after) | [STRAFTER](https://www.w3.org/TR/sparql11-query/#func-strbefore) | | |
| [fn:matches](https://www.w3.org/TR/xpath-functions/#func-matches) | [REGEX](https://www.w3.org/TR/sparql11-query/#func-regex) | | |
| [fn:replace](https://www.w3.org/TR/xpath-functions/#func-replace) | [REPLACE](https://www.w3.org/TR/sparql11-query/#func-replace) | | |
| [fn:tokenize](https://www.w3.org/TR/xpath-functions/#func-tokenize) | x | | |
| [fn:analyze-string](https://www.w3.org/TR/xpath-functions/#func-analyze-string) | x | | |
| **[Functions that manipulate URIs](https://www.w3.org/TR/xpath-functions/#anyURI-functions)** |
| [fn:resolve-uri](https://www.w3.org/TR/xpath-functions/#func-resolve-uri) | x | YES | |
| [fn:encode-for-uri](https://www.w3.org/TR/xpath-functions/#func-encode-for-uri) | [ENCODE_FOR_URI](https://www.w3.org/TR/sparql11-query/#func-encode) | | |
| [fn:iri-to-uri](https://www.w3.org/TR/xpath-functions/#func-iri-to-uri) | x | | |
| [fn:escape-html-uri](https://www.w3.org/TR/xpath-functions/#func-escape-html-uri) | x | | |