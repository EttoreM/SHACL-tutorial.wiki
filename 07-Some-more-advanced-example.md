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

## Checks on the IRI of target nodes

Sometimes we want to apply rules to the IRI (`@id`) of target nodes. This can be tricky because SHACL's built-in string constraints (e.g., `sh:pattern`, `sh:minLength`, `sh:maxLength`) apply to literals, not IRIs. The following example shows a way to get the literal value of the IRIs upon which the desired rules can be tested.
In particular we want to check that the IRIs of nodes representing Organizations are PID permalinks (ROR, ISNI, or Wikidata).

```turtle
@prefix sh:     <http://www.w3.org/ns/shacl#> .
@prefix rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix schema: <http://schema.org/> .
@prefix ex:     <http://example.org/shapes#> .

ex:OrganizationIdIsPIDPermalink
  a sh:NodeShape ;
  sh:name "Organization IRI must be a PID permalink" ;
  sh:description "An Organization’s @id SHOULD be a PID permalink (ROR, ISNI, or Wikidata)." ;
  sh:severity sh:Warning ;

  # 1) Start from the class IRI itself (not its instances).
  sh:targetNode schema:Organization ;

  # 2) Walk inverse rdf:type to reach all instances of schema:Organization.
  #    The value nodes here are the instance nodes themselves.
  sh:property [
    a sh:PropertyShape ;
    sh:name "Organization instance IRI" ;
    sh:description "Each Organization instance IRI SHOULD be a PID permalink." ;

    sh:path [ sh:inversePath rdf:type ] ;

    # Optional: require at least one instance; remove if you don't want
    # an empty graph (no Organizations) to be reported.
    # sh:minCount 1 ;

    # Ensure we are checking IRIs (not blank nodes).
    sh:nodeKind sh:IRI ;

    # Match the string form of the IRI against approved PID patterns.
    # - ROR: https://ror.org/0XXXXXXX## (Crockford base32 + 2 digits)
    # - ISNI: https://isni.org/isni/NNNNNNNNNNNNNNNX (X allowed as checksum)
    # - Wikidata: https://www.wikidata.org/entity/Q<digits> (or without www)
    sh:pattern "^(?:https://ror\\.org/0[0-9a-hjkmnp-tv-z]{6}[0-9]{2}|https://isni\\.org/isni/\\d{15}[\\dX]|https://(?:www\\.)?wikidata\\.org/entity/Q[1-9]\\d*)$" ;
    sh:flags "i" ;

    sh:message "Organization @id SHOULD be a PID permalink (ROR, ISNI, or Wikidata)." ;
  ] .

```

The statement `sh:targetNode schema:Organization ;` targets the **class** `schema:Organization` (note the difference from `sh:targetClass schema:Organization`, which would target all _instances_ of that class).

The statement `sh:path [ sh:inversePath rdf:type ] ;` traverses the attribute `rdf:type` in the inverse direction, yielding all instances of that class (the subjects of `?s rdf:type schema:Organization`). This may seem equivalent to use `sh.subjectOf` but the difference is that what is actually returned are the _values_ of the IRI of the subjects, not the whole instances.

So, what the script does is:
1. starting from the class `schema:Organization` as the `sh:targetNode` of the shape;
2. traverse in inverse the property `@type` so as to reach all the instances of schema:Organization
3. behind the hood extract and return the value of the IRI of such instances

The rest of the code checks that those values conform to apecific regex patterns that would quilify them as valid permalink.
