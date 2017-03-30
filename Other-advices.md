# XSPARQL evaluates only the first sparql/xQuery query

Example:
```
let $check := xs:gYearMonth("2016-12")
let $en := "en"
for $x in doc($xml)/LOUFile/ContentDate
construct {foaf:dfd foaf:fdsf {$check}@{$en}.
           foaf:s1 foaf:p1 "o1"@{"en"}.}
return $check
```
outputs:
```
foaf:dfd  foaf:fdsf  "2016-12"@en^^xs:gYearMonth .
foaf:s1  foaf:p1  "o1"@en .
```
while
```
let $check := xs:gYearMonth("2016-12")
let $en := "en"
for $x in doc($xml)/LOUFile/ContentDate
return $check
construct {foaf:dfd foaf:fdsf {$check}@{$en}.
           foaf:s1 foaf:p1 "o1"@{"en"}.}
```
outputs: `2016-12`
# Construct in function
When writing function to construct triples, the first command should be let/for e.g.:

this trows error:
```
declare function local:rdf_analysis ($url as xs:string) {
    construct {
      foaf:sdsa foaf:analysis <{$url}>.
    }
};
```
this works fine:
```
declare function local:rdf_analysis ($url as xs:string) {
  let $url := $url
    construct {
      foaf:sdsa foaf:analysis <{$url}>.
    }
};
```
# Builtin Namespaces
The extension functions namespace is `xsparql:` (eg see [getRDBTables](https://github.com/semantalytics/xsparql/blob/master/xsparql-evaluator/src/main/java/org/sourceforge/xsparql/xquery/saxon/getRDBTablesExtFunction.java#L75))
```sparql
prefix xsparql: <http://xsparql.deri.org/demo/xquery/sparql-functions.xquery>
```
It is predefined, so doesn't need to be declared (eg see [dm.xsparql](https://github.com/semantalytics/xsparql/blob/master/xsparql-evaluator/src/main/resources/rdb2rdf/dm.xsparql)).

Note that [sparql-functions.xquery](https://github.com/semantalytics/xsparql/tree/master/xsparql-rewriter/src/main/resources/xquery/sparql-functions.xquery) refers to the  extension namespace as `xsparql:`
```xquery
module namespace  sparql = "http://xsparql.deri.org/demo/xquery/sparql-functions.xquery" ;
module namespace _xsparql = "http://xsparql.deri.org/demo/xquery/xsparql.xquery";
```
Don't use functions from the internal namespace `_xsparql`

