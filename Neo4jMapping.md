OWL -&gt; Neo4j Translations
============================

**TestAnnotationAssertionLiteral**

    Prefix(:=<http://example.org/>)

    Ontology(:TestAnnotationAssertionLiteral
    Declaration(AnnotationProperty(:p))
    AnnotationAssertion(:p :i "foo")
    )

![](images/TestAnnotationAssertionLiteral.png)

**TestAnnotationAssertionObject**

    Prefix(:=<http://example.org/>)

    Ontology(:TestAnnotationAssertionObject
    Declaration(AnnotationProperty(:p))
    AnnotationAssertion(:p :i :j)
    )

![](images/TestAnnotationAssertionObject.png)

**TestClassAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestClassAssertion
    Declaration(Class(:c))
    Declaration(NamedIndividual(:i))
    ClassAssertion(:c :i)
    ClassAssertion(:c _:anonymousIndividual)
    )

![](images/TestClassAssertion.png)

**TestEquivalentClasses**

    Prefix(:=<http://example.org/>)

    Ontology(:TestEquivalentClass
    EquivalentClasses(:x :y :z)
    )

![](images/TestEquivalentClasses.png)

**TestEquivalentToIntersectionOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestEquivalentToIntersectionOf
    Declaration(ObjectProperty(:p))
    EquivalentClasses(:definedClass ObjectIntersectionOf( :genus ObjectSomeValuesFrom(:p :fillerClass)))
    )

![](images/TestEquivalentToIntersectionOf.png)

**TestExistentialClassAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestExistentialClassAssertion
    Declaration(ObjectProperty(:p))
    ClassAssertion( ObjectSomeValuesFrom(:p :c) :i)
    )

![](images/TestExistentialClassAssertion.png)

**TestGCISubClassOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestGCISubclassOf
    Declaration(ObjectProperty(:p))
    SubClassOf(ObjectSomeValuesFrom(:p :subclass) ObjectSomeValuesFrom(:p :superclass))
    )

![](images/TestGCISubClassOf.png)

**TestInferredEdges**

    Prefix(:=<http://example.org/>)

    Ontology(:TestInferredEdges

    # primitive hierarchy
    SubClassOf(:a :root)
    SubClassOf(:b :a)
    SubClassOf(:c :b)
    SubClassOf(:d :c)
    SubClassOf(:e :d)

    # equivalence axioms sufficient to build complete hierarchy
    EquivalentClasses(:ax ObjectSomeValuesFrom(:p :a))
    EquivalentClasses(:bx ObjectSomeValuesFrom(:p :b))
    EquivalentClasses(:cx ObjectSomeValuesFrom(:p :c))
    EquivalentClasses(:dx ObjectSomeValuesFrom(:p :d))
    EquivalentClasses(:ex ObjectSomeValuesFrom(:p :e))

    # derived partially asserted hierarchy

    SubClassOf(:ax :root)
    SubClassOf(:bx :ax)
    SubClassOf(:cx :bx)
    SubClassOf(:dx :root)   ## link to be repaired
    SubClassOf(:ex :dx)

    )

![](images/TestInferredEdges.png)

**TestObjectPropertyAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestObjectPropertyAssertion
    Declaration(ObjectProperty(:p))
    ObjectPropertyAssertion(:p :i :j)
    )

![](images/TestObjectPropertyAssertion.png)

**TestPun**

    Prefix(:=<http://example.org/>)

    Ontology(:TestPun
    Declaration(ObjectProperty(:p))
    ObjectPropertyAssertion(:p :i :j)
    SubClassOf(:i :k)
    )

![](images/TestPun.png)

**TestSubAnnotationPropertyOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubAnnotationPropertyOf
    SubAnnotationPropertyOf(:subproperty :superproperty)
    )

![](images/TestSubAnnotationPropertyOf.png)

**TestSubClassOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclassOf
    SubClassOf(:subclass :superclass)
    )

![](images/TestSubClassOf.png)

**TestSubClassOfAnnotation**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclassOf
    SubClassOf(
    Annotation(:foo "bar"^^xsd:string) 
    :subclass :superclass)
    )

![](images/TestSubClassOfAnnotation.png)

**TestSubClassOfExistential**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclassOfExistential
    Declaration(ObjectProperty(:p))
    SubClassOf(:subclass ObjectSomeValuesFrom(:p :superclass))
    )

![](images/TestSubClassOfExistential.png)

**TestSubObjectPropertyChainOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubObjectPropertyChainOf
    SubObjectPropertyOf(ObjectPropertyChain(:p1 :p2) :p3)
    )

![](images/TestSubObjectPropertyChainOf.png)

**TestSubObjectPropertyOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubObjectPropertyOf
    SubObjectPropertyOf(:subproperty :superproperty)
    )

![](images/TestSubObjectPropertyOf.png)
