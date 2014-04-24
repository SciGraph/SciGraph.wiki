# Background

A graph is a set of nodes (vertices) and edges:

    G = <V,E>

An edge E is tuple consisting of a source and target node, an edge
type (property) and any number of annotations (tag value pairs)

    E = <S,R,T,A*>

A path P is any sequence of edges connecting a source/starting node
and target/end node, where each edge in the chain is connected to the
successor edge's start node via its end node.

Paths can be restricted by Path rules.

# Mapping OWL to graphs

## SubClassOf axioms

between named classes:

    SubClassOf(C D)  where C and D are named classes
    ===>
    <C owl:subClassof D>

for class expressions:

    SubClassOf(C SomeValuesFrom(P D))
    ===>
    <C owl:subClassof SomeValuesFrom(P D)>
    <SomeValuesFrom(P D) P D>

then via a further reduction step      

    <C owl:subClassof SomeValuesFrom(P D)>
    <SomeValuesFrom(P D) P D>
    ===>
    <C P D {type:SomeValuesFrom}>

More generally:

    <C owl:subClassof x>
    <x P D>
    ===>
    <C P D {type:Type(x)}>

Where x is an anonymous OWL class expression

## Equivalence Axioms

    EquivalentClasses(C D ... )
    ===>
    <C owl:equivalentTo D>
    ...

## PropertyAssertions

    ObjectPropertyAssertion(P I J)
    ===>
    <I P J {type:ObjectPropertyAssertion}>

same idea for APE, DPE
