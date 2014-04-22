* How can an ontology be loaded into a Neo4j graph?

 `mvn exec:java -Dexec.mainClass=edu.sdsc.scigraph.owlapi.OwlLoader -Dexec.arguments="-c src/test/resources/loadExample.yaml"`
  Customize `loadExample.yaml` as necessary. You may also want to set your `MAVEN_OPTS` environment variable to allow better performance: `-server -d64 -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:+CMSParallelRemarkEnabled -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:+UseBiasedLocking -XX:NewRatio=2 -Xms8G -Xmx16G -XX:-ReduceInitialCardMarks` (depending on the memory available to you).