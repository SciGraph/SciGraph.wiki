## !!!Currently broken with Neo4j 3!!!
Workaround: Modify the file `neo4j-community-3.0.x/bin/neo4j-shared.sh` and manually add:
```
build_classpath() {
 CLASSPATH="${NEO4J_PLUGINS}:${NEO4J_CONF}:${NEO4J_LIB}/*:${NEO4J_PLUGINS}/*:/path/to/SciGraph/SciGraph-core/target/*"
}
```


***


[`neo4j-shell`](http://neo4j.com/docs/stable/shell.html) is a great tool for querying, traversing, and analyzing Neo4j graphs. It can also load a SciGraph graph but SciGraph uses custom lucene analyzers (aka "legacy indexes") which aren't available to `neo4j-shell` unless you add them to the classpath. Note that because of the way the `neo4j-shell` script launches Java you can't just modify your classpath environment variable. To adjust the classpath:

* Run `mvn package` in `SciGraph-core`

* Launch `neo4j-shell` like this:
 
````
    CLASSPATH_PREFIX=/path/to/SciGraph-core/target/* neo4j-shell -path /path/to/a/SciGraph
````

* Run a query like:

````
    START n = node:node_auto_index(label='foo')
    MATCH (n)
    RETURN n;
````