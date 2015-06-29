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
    owls:Profile a_profile .

: a_profile 
    a owls:Profile ;
    # equivalentTo dc:title
    owls:serviceName "A WCS" ;
    # equivalentTo dc:description
    owls:textDescription "This is our first WCS service profile in turtle." ;
    # referencing a foaf person or organization
    owls:contactInformation :wcs_contact ;

    # the keywords as a semicolon-delimited string
    dc:subject "turtles ; biodiversity ; wetlands ; boulder ;" ;
    esip:Keyword "turtles ; biodiversity ; wetlands ; boulder ;" ;
    
    # the spatial reference information
    dcat:spatial "POLYGON((0 0,4 0,4 4,0 4,0 0),(1 1, 2 1, 2 2, 1 2,1 1))" ;
    esip:BoundingBox :a_profiles_bbox ;

    dcat:temporal "2000-01-15T00:45:00Z/2010-01-15T00:06:00Z" ;
    # note: there is some notion of time in esip but I don't understand the format. 
   
    bcube:version "1.1.2" ;
    dc:language "eng" ;

    # some parameters
    owls:hasParameter :first_service_parameter,
        :second_service_parameter ;

    # the service category (the protocol?)
    owls:ServiceCategory :service_category .

:wcs_contact
    a foaf:Person ;
    foaf:name "A. Researcher" ;
    rdfs:label "A GIS Person" .

:service_category
    a owls:ServiceCategory ;
    # this is also not really the correct usage (it is an enumeration?)
    owls:categoryName "Response Types" ;
    owls:taxonomy "OGC" .
 
:a_profiles_bbox
    a esip:BoundingBox ;
    # these are not correct as far as mapping to the wkt, fyi. that isn't even a proper bbox!
    esip:northBound "4.0"^^<http://www.w3.org/2001/XMLSchema#decimal> ;
    esip:southBound "0.0"^^<http://www.w3.org/2001/XMLSchema#decimal> ;
    esip:eastBound "2.0"^^<http://www.w3.org/2001/XMLSchema#decimal> ;
    esip:westBound "1.0"^^<http://www.w3.org/2001/XMLSchema#decimal> .

:first_service_parameter
    a owls:ServiceParameter ;
    owls:serviceParameterName "Request" ;
    owls:Parameter :first_parameter .

:second_service_parameter
    a owls:ServiceParameter ;
    owls:serviceParameterName "Version" ;
    owls:Parameter :second_parameter .

:first_parameter
    a owls:Parameter ;
    rdfs:label "Request" .

:second_parameter
    a owls:Parameter ;
    rdfs:label "Version" .

```

##### Example 2. A Dataset



##### Example 3. A Metadata Record
