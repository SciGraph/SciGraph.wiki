OWL -\> Neo4j Translations
==========================

**TestAnnotationAssertionLiteral**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(AnnotationProperty(:p))
    AnnotationAssertion(:p :i "foo")
    )

![](images/TestAnnotationAssertionLiteral.png)

**TestAnnotationAssertionObject**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(AnnotationProperty(:p))
    AnnotationAssertion(:p :i :j)
    )

![](images/TestAnnotationAssertionObject.png)

**TestClassAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestClassAssertion
    ClassAssertion(:c :i)
    )

![](images/TestClassAssertion.png)

**TestEquivalentClasses**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    EquivalentClasses(:x :y :z)
    )

![](images/TestEquivalentClasses.png)

**TestEquivalentToIntersectionOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    EquivalentClasses(:definedClass ObjectIntersectionOf( :genus ObjectSomeValuesFrom(:p :fillerClass)))
    )

![](images/TestEquivalentToIntersectionOf.png)

**TestExistentialClassAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestClassAssertion
    Declaration(ObjectProperty(:p))
    ClassAssertion( ObjectSomeValuesFrom(:p :c) :i)
    )

![](images/TestExistentialClassAssertion.png)

**TestGCISubClassOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    SubClassOf(ObjectSomeValuesFrom(:p :subclass) ObjectSomeValuesFrom(:p :superclass))
    )

![](images/TestGCISubClassOf.png)

**TestObjectPropertyAssertion**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    ObjectPropertyAssertion(:p :i :j)
    )

![](images/TestObjectPropertyAssertion.png)

**TestSubAnnotationPropertyOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubAnnotationPropertyOf(:subproperty :superproperty)
    )

![](images/TestSubAnnotationPropertyOf.png)

**TestSubClassOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubClassOf(:subclass :superclass)
    )

![](images/TestSubClassOf.png)

**TestSubClassOfExistential**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    Declaration(ObjectProperty(:p))
    SubClassOf(:subclass ObjectSomeValuesFrom(:p :superclass))
    )

![](images/TestSubClassOfExistential.png)

**TestSubObjectPropertyChainOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubObjectPropertyOf(ObjectPropertyChain(:p1 :p2) :p3)
    )

![](images/TestSubObjectPropertyChainOf.png)

**TestSubObjectPropertyOf**

    Prefix(:=<http://example.org/>)

    Ontology(:TestSubclass
    SubObjectPropertyOf(:subproperty :superproperty)
    )

![](images/TestSubObjectPropertyOf.png)

