Post processors are meant to modify the graph right after the standard graph load occurs.

* [Clique merge](https://github.com/SciGraph/SciGraph/wiki/Post-processors#clique-merge)

## Clique merge

## Motivation 

Two different ontologies can use different IDs to describe the same entity. This instances will typically be connected with the axiom `equivalentClass` or `sameAs`. However one of those two ontologies may have different or more information than the other, which still holds for the equivalent node. Instead of traversing the set of equivalent nodes, called cliques, and gathering the different information of interests, they can be consolidate ahead of time.

## Solution

Within a clique, a leader is chosen to represent the entire clique. All the edges from the non-leaders will be moved to the leader. Only the equivalent edge with the leader will remain.

The leader is prioritized on 3 levels.

1. Annotation
  * Nodes annotated with a specific annotation will be used in priority as leader. If two nodes within the same clique have the annotation, it'll fallback on 2.
2. Prefix prioritization
  * Provide a list of prefixes to prioritize. If this fails to select a leader, we fallback on 3.
3. Alphabetical order
  * Will select the first node in alphabetical order.

## Usage
The clique post processor is enabled and configurable in the yaml load file:

```
cliqueConfiguration:
  relationships:
    - [list of relationships that define a clique]
    - ...
  leaderAnnotation: [Annotation in the ontology to design a leader]
  leaderPriority:
    - [list of prefixes to prioritize]
    - ...
  leaderForbiddenLabels:
    - [list of Neo4j labels which cannot be leaders]
    - ..
  batchCommitSize: [Optional int to define commits after x nodes have been processed. Influences the memory usage.]
```

For example:
```
cliqueConfiguration:
  relationships:
    - sameAs
    - equivalentClass
  leaderAnnotation: https://monarchinitiative.org/MONARCH_cliqueLeader
  leaderPriority:
    - http://www.ncbi.nlm.nih.gov/gene/
    - http://www.ncbi.nlm.nih.gov/pubmed/
    - http://purl.obolibrary.org/obo/NCBITaxon_
    - http://identifiers.org/ensembl/
    - http://purl.obolibrary.org/obo/OMIM_
    - http://purl.obolibrary.org/obo/DOID_
    - http://www.orpha.net/ORDO/Orphanet_
    - http://purl.obolibrary.org/obo/HP_
    - http://purl.obolibrary.org/obo/MP_
    - http://purl.obolibrary.org/obo/ZP_
  leaderForbiddenLabels:
    - anonymous
  batchCommitSize: 100000
```