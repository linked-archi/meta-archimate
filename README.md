# Linked.Archi ArchiMate assets

Linked.Archi represents ArchiMate concepts as RDF vocabularies, taxonomies, and validation rules. The two metamodel manifests list the assets that tools use for each version.

| Suite | Source | Published entry |
| --- | --- | --- |
| ArchiMate 4.0 | [Metamodel](4.0/archimate4-metamodel.ttl) | [ArchiMate 4.0 assets](https://meta.linked.archi/archimate4/metamodel/) |
| ArchiMate 3.2 | [Metamodel](3.2/archimate3.2-metamodel.ttl) | [ArchiMate 3.2 assets](https://meta.linked.archi/archimate3/metamodel/) |
| ArchiMate 3.1 and 3.0 | [3.1 ontology](3.1/archimate3.1-onto.ttl), [3.0 ontology](3.0/archimate3-onto.ttl) | [3.1 ontology](https://meta.linked.archi/archimate3/onto/3.1), [3.0 ontology](https://meta.linked.archi/archimate3/onto/3.0) |

The [shared framework](archimate-framework.ttl) identifies ArchiMate across versions. The [module manifest](module.json) records the source files, canonical namespaces, and published icon paths. The suites use the [Linked.Archi Core vocabulary](https://meta.linked.archi/core/). Relationship tables use RDF 1.2 Turtle.

## Ontology versions and namespaces

| Suite | Canonical ontology IRI | Declared `owl:versionIRI` |
| --- | --- | --- |
| 4.0 | `https://meta.linked.archi/archimate4/onto#` | `https://meta.linked.archi/archimate4/onto/4.0#` |
| 3.2 | `https://meta.linked.archi/archimate3/onto#` | `https://meta.linked.archi/archimate3/onto/3.2#` |
| 3.1 | `https://meta.linked.archi/archimate3/onto/3.1#` | — |
| 3.0 | `https://meta.linked.archi/archimate3/onto/3.0#` | — |

The legacy 3.0 and 3.1 ontologies are independent graphs. Use the ontology IRI for the suite your model conforms to. For differences between the suites, see the [3.2 and 4.0 comparison](https://meta.linked.archi/docs/guide/archimate/archimate-3.2-vs-4.0/).

## Finding assets

The metamodel manifests tie the ontology, validation shapes, SKOS taxonomy, viewpoints, and visual notation together. Select the assets for the model's version.

| Asset | 3.2 | 4.0 |
| --- | --- | --- |
| Ontology | [Vocabulary](3.2/archimate3.2-onto.ttl) | [Vocabulary](4.0/archimate4-onto.ttl) |
| Taxonomy | [SKOS classification](3.2/archimate3.2-tax.ttl) | [SKOS classification](4.0/archimate4-tax.ttl) |
| Validation | [Relationship shapes](3.2/archimate3.2-relationship-shapes.ttl), [element shapes](3.2/archimate3.2-element-shapes.ttl) | [Relationship shapes](4.0/archimate4-relationship-shapes.ttl), [element shapes](4.0/archimate4-element-shapes.ttl) |
| Derivation | [Rules](3.2/archimate3.2-derivation-rules.ttl), [relationship tables](3.2/archimate3.2-relationship-tables.ttl) | [Rules](4.0/archimate4-derivation-rules.ttl), [relationship tables](4.0/archimate4-relationship-tables.ttl) |
| Presentation | [Notation](3.2/archimate3.2-notation.ttl), [viewpoints](3.2/archimate3.2-viewpoints.ttl), [contexts](3.2/archimate3.2-presentation-contexts.ttl) | [Notation](4.0/archimate4-notation.ttl), [viewpoints](4.0/archimate4-viewpoints.ttl), [contexts](4.0/archimate4-presentation-contexts.ttl) |
| Deliverables | [Templates](3.2/archimate3.2-deliverable-templates.ttl), [model questions](3.2/archimate3.2-questions.ttl) | [Templates](4.0/archimate4-deliverable-templates.ttl), [model questions](4.0/archimate4-questions.ttl) |

The manifests also name type-level cross-language mappings. See the [ArchiMate 3.2 to 4.0 mapping](https://meta.linked.archi/crossmappings/archimate3-archimate4/) for a mapping between the two suites.

## Modelling and validation

The ontology uses OWL for the vocabulary and SHACL to express constraints such as valid source and target combinations. SKOS classifies elements and relationship types for navigation and palettes. Linked.Archi uses an unqualified predicate for graph traversal, a qualified class, and a qualified predicate connecting the source to the relationship resource. RDF 1.2 `rdf:reifies` bridges the direct triple and its qualified resource. See the [relationship modelling guide](https://meta.linked.archi/docs/guide/relationship-modeling-guide/) and the [ArchiMate design decisions](https://meta.linked.archi/docs/guide/archimate/design-decisions/).

The relationship shapes validate qualified relationship instances and direct triples. The element shapes apply conditions specific to model instances. Load the applicable shapes alongside the ontology when validating a model. See the [validation guide](https://meta.linked.archi/docs/guide/validation/).

## Derivation rules

Each suite has its own rules and relationship tables. A valid derivation asserts the direct triple and describes its qualified relationship, including provenance and certainty. A potential derivation produces a proposition for the modeller to confirm. Its resource reifies the candidate triple and records provenance and certainty. The relationship tables constrain the result. See the [derivation design decision](https://meta.linked.archi/docs/guide/design-decisions/#dd-28-rule-derived-triples-land-in-their-own-graph) and [IRI minting guidance](https://meta.linked.archi/docs/guide/iri-minting/#derived-relationships).

## Contributing

Changes follow the [contributor rules](https://github.com/linked-archi/meta-index/blob/main/AGENTS.md) of `meta-index`, which validates these files and builds [meta.linked.archi](https://meta.linked.archi/) from them.

## Rights

See the [licence notices](LICENSE.md) for the modelling work and the source rights. ArchiMate is a registered trademark of The Open Group in the United States and other countries. This repository is not the official ArchiMate documentation and is not endorsed by The Open Group.
