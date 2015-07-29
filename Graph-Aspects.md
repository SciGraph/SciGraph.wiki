# What are "graph aspects"

Graph aspects are like Aspect Oriented Programming - but for graphs. They enable cross cutting graph mutations for a variety of reasons.

As an example, consider a domain that includes evidence for pairs of nodes (ie subject / object). The domain model look something like this:

![](aspect-images/noaspect.png)

where the association contains metadata about the fact that `thing0` causes `thing1`. This pattern would be very trivial to capture with Cypher:

````
MATCH path = (a)-[:causes]->(b),
      (a)<-[:subject]-(metadata)-[:object]->(b)
RETURN path, metadata
````

In this case the path from `a` to `b` is of interest but the metadata is also useful to return. As paths from `a` to `b` become more complex, so do queries to get all of their evidence. Consider:

![](aspect-images/aspect.png)

or 

![](aspect-images/manyaspect.png)

where the path between the start of the causation and the end of the causation is unknown.
