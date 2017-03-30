### Working with Constructed Datasets
Purpose: create temporary data source (intermediary RDF graph), then use in the same query as data source. Use cases:
- Query aggregated data using XQuery's built-in functions.
- Manually optimize queries by preselecting relevant parts of a data source.

Simple example from the [MS thesis](http://stefanbischof.at/masterthesis/thesis), p48 (70 of 205); a complete example at the next page:
```xquery
let $tempGraph := ... construct { ... }
for *
from $tempGraph
where {...} 
return ...
```

Function:
- `_xsparql:turtleGraphToURI($prefixes,$turtle)`: write a temp file and return a `file:` URI to it (ending in `sparqlGraph.n3`)
