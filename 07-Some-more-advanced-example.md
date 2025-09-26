## Reverse property

### Using SPARQL to select the target of a `sh:NodeShape`

Sometimes we need to apply rules to nodes that satisfy some constraints. Depending on the complexity of those constraints, selecting target nodes with core SHACL can be cumbersome and lead to convoluted shapes. `sh:SPARQLTarget` lets us fine-tune target selection using a SPARQL queries.

In the example below we ensure that when a **Person** is the agent of a **CreateAction**, any affiliation that Person has is of type **Organization**.

```turtle
@prefix sh:     <http://www.w3.org/ns/shacl#> .
@prefix schema: <http://schema.org/> .
@prefix ex:     <http://example.org/shapes#> .

ex:AgentAffiliationIsOrganization
    a sh:NodeShape ;
    sh:severity sh:Violation ;
    sh:description "If a Person is the agent of a CreateAction, any affiliation they have MUST be an Organization." ;

    # Target Persons who are agents of a CreateAction and already have an affiliation.
    sh:target [
        a sh:SPARQLTarget ;
        sh:select """
            PREFIX schema: <http://schema.org/>
            SELECT DISTINCT ?this WHERE {
              ?action a schema:CreateAction ;
                      schema:agent ?this .
              ?this a schema:Person ;
                    schema:affiliation ?aff .
            }
        """
    ] ;

    # For those targets, each affiliation value must be a schema:Organization.
    sh:property [
        sh:path schema:affiliation ;
        sh:class schema:Organization ;
        sh:message "The affiliation (if any) of a CreateAction's agent must be a schema:Organization." ;
    ] .
```

The SPARQL query:

```sparql
PREFIX schema: <http://schema.org/>
SELECT DISTINCT ?this WHERE {
  ?action a schema:CreateAction ;
            schema:agent ?this .
  ?this a schema:Person .
  ?this schema:affiliation ?aff .
}
```

selects all `schema:Person` nodes that:
* are the object of `schema:agent` for some `schema:CreateAction`, and
* have at least one `schema:affiliation` value.

The bindings for `?this` become the target nodes of the shape; the property shape (`sh:property`) then checks that each `schema:affiliation` value is a `schema:Organization`.

