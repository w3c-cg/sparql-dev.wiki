### pi

Signature
```
 xsd:double  PI ()
```
Returns an fixed approximation of PI.

This function is the same as math:PI.
```sparql
ASK {FILTER(PI() = "3.141592653589793"^^xsd:double)}
```
Should return true