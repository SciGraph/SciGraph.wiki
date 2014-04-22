* How can an ontology be loaded into a Neo4j graph?

 `mvn exec:java -Dexec.mainClass=edu.sdsc.scigraph.owlapi.OwlLoader -Dexec.arguments="-c src/test/resources/loadExample.yaml"`
  Customize `loadExample.yaml` as necessary.