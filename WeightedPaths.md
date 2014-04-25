In some cases massive numbers of paths will be generated. As well as filtering by property type (or chains of property types) we want to be able to weight paths (and abandon paths if they look unpromising?).

This page is for ideas for weighting schemes. E.g. if a node is frequently traversed (e.g. a hub protein in a PPI; OR a generic ontology class in a LCS SubClassOf-inverse(SubClassOf) path) then scores lower.

## Enrichment, Phenologs

Given an input set of source nodes V = v1, v2, …, vn

For any target node w in W

Calculate the number of nodes in V for which there exists a path to w, i.e.

    | { v in V : <v .. w> in Paths } |

Then calculate the probability that this number or higher would arise by chance; e.g. by hypergeometric distribution

Return ranked list of w in W.





### Basic Enrichment Example

 * source nodes are genes: ...
 * target nodes are drawn from the set of phenotype terms
 * valid paths are either simple one-step connections from genes to phenotype terms via has_phenotype, or extensions of this path via owl:subClassOf / owl:equivalentTo

Minor variant: also allow connections via orthology links

### Variant: Enriched paths

perform ranking and probability calculation on paths rather than target vertices.

We would need a way to reduce paths, transitive reduction or property chain reasoning

### Example

## Similarity

### Basic Similarity

Given an input node v in V,

For any target node w in W,

calculate minimal path between v and w

Variant: score paths according to frequency of inferred incoming
edges, such that less frequent paths scored higher.

Example:

 * source disease node v = ...
 * target gene node w = 
 * path is over has_phenotype, subClassOf, and inverses

Variant: allow crossing over gene interactions

### More advanced similarity

Here we need to combine multiple paths, maximize heterogeneity
