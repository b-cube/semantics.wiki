Some examples, in turtle, of the representations using our ontology mappings. Note, these are intended to reuse existing ontologies. 

The ontologies:

- OWL-S (prefix owls)
- ESIP DATA (prefix esip)
- the standard set of rdf/dublin core (rdf, rdfs, dc, dcat, xsd)
- FOAF (prefix foaf)

Any entity, object or data property that can't be associated with an existing object will be tagged with the **bcube** prefix.

##### Example 1. An OWL-S ServiceProfile

```
:a_service_profile
    a owls:ServiceProfile ;
    owls:Profile a_profile ;

: a_profile 
    a owls:Profile ;
    owls:serviceName
```

##### Example 2. A Dataset



##### Example 3. A Metadata Record

