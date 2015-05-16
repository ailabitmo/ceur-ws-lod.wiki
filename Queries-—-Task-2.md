## Q2.1

```sparql
SELECT ?resource_iri  ?affiliation_fullname  ?author_iri  ?author_fullname WHERE {
    VALUES ?paper {
        <http://ceur-ws.org/Vol-1215/#paper-01>
        <http://ceur-ws.org/Vol-1302/#invited>
        <http://ceur-ws.org/Vol-1302/#paper2>
    }

    ?author_iri foaf:made ?paper .
    ?author_iri foaf:name ?author_fullname .
    ?author_iri swrc:affiliation ?resource_iri .
    ?resource_iri bibo:name ?affiliation_fullname
}
```

## Q2.2

```sparql
SELECT DISTINCT ?paper_iri ?title {
    VALUES ?workshop {
        <http://ceur-ws.org/Vol-315/>
    }

    ?paper_iri dcterms:partOf ?workshop .
    ?author_iri foaf:made ?paper_iri .
    ?paper_iri dc:title ?title .
    ?author_iri swrc:affiliation ?org_iri .
    ?org_iri dbpedia-owl:country ?country_iri .
    ?country_iri foaf:name ?country_name .
    FILTER (?country_name='Germany')

    }

```

## Q2.3

```sparql
SELECT DISTINCT ?resource_iri ?title ?doi WHERE {
    VALUES ?paper {
        <http://ceur-ws.org/Vol-1302/#paper7>
    } .
    ?paper bibo:cites ?resource_iri .
    ?resource_iri bibo:title ?title
    OPTIONAL { ?resource_iri bibo:doi ?doi }
}
```
