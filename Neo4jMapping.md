OWL -\> Neo4j Translations
==========================

**TestAnnotationAssertionLiteral**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(AnnotationProperty(:p))
    AnnotationAssertion(:p :i "foo")
    )

![](TestAnnotationAssertionLiteral.png)

**TestAnnotationAssertionObject**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(AnnotationProperty(:p))
    AnnotationAssertion(:p :i :j)
    )

![](TestAnnotationAssertionObject.png)

**TestClassAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestClassAssertion
    ClassAssertion(:c :i)
    )

![](TestClassAssertion.png)

**TestEquivalentClasses**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    EquivalentClasses(:x :y :z)
    )

![](TestEquivalentClasses.png)

**TestEquivalentToIntersectionOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    EquivalentClasses(:definedClass ObjectIntersectionOf( :genus ObjectSomeValuesFrom(:p :fillerClass)))
    )

![](TestEquivalentToIntersectionOf.png)

**TestExistentialClassAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestClassAssertion
    Declaration(ObjectProperty(:p))
    ClassAssertion( ObjectSomeValuesFrom(:p :c) :i)
    )

![](TestExistentialClassAssertion.png)

**TestGCISubClassOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    SubClassOf(ObjectSomeValuesFrom(:p :subclass) ObjectSomeValuesFrom(:p :superclass))
    )

![](TestGCISubClassOf.png)

**TestObjectPropertyAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    ObjectPropertyAssertion(:p :i :j)
    )

![](TestObjectPropertyAssertion.png)

**TestSubAnnotationPropertyOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubAnnotationPropertyOf(:subproperty :superproperty)
    )

![](TestSubAnnotationPropertyOf.png)

**TestSubClassOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubClassOf(:subclass :superclass)
    )

![](TestSubClassOf.png)

**TestSubClassOfExistential**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    SubClassOf(:subclass ObjectSomeValuesFrom(:p :superclass))
    )

![](TestSubClassOfExistential.png)

**TestSubObjectPropertyChainOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubObjectPropertyOf(ObjectPropertyChain(:p1 :p2) :p3)
    )

![](TestSubObjectPropertyChainOf.png)

**TestSubObjectPropertyOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubObjectPropertyOf(:subproperty :superproperty)
    )

![](TestSubObjectPropertyOf.png)

