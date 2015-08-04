# Using [OpenRefine](http://openrefine.org/) with SciGraph

SciGraph can act as a [reconciliation service](https://github.com/OpenRefine/OpenRefine/wiki/Reconciliation-Service-API) for OpenRefine, allowing clients to resolve tabular data against ontological terms loaded into a graph. The OpenRefine services reside at [http://localhost:9000/scigraph/refine/reconcile/](http://localhost:9000/scigraph/refine/reconcile/).

## Tutorial

You can see an example of the OpenRefine services in action by following the following steps:

1. Follow the [getting started](https://github.com/SciGraph/SciGraph#getting-started) steps to generate a run the REST services with the pizza graph. Leave the rest services running.
2. Launch OpenRefine:
  * If you used the Vagrant box you can simply open another shell, `vagrant ssh` into the box again, and run `./runOpenRefine.sh`.
  * Alternatively [download OpenRefine](http://openrefine.org/download.html) and follow the platform specific directions to launch it.
3. Browse to [http://localhost:3333](http://localhost:3333).
4. Choose `Create Project` and pick `Web Addresses (URLs)`.
5. Enter [https://raw.githubusercontent.com/SciGraph/SciGraph/master/src/test/resources/pizza-stuff.csv](https://raw.githubusercontent.com/SciGraph/SciGraph/master/src/test/resources/pizza-stuff.csv).
6. Click `Next`.
7. Click `Create`.
8. Click the down arrow next to the `Pizza Stuff` column.
9. Choose `Reconcile -> Start Reconciling...`.
10. Click `Add Standard Service`.
11. Enter the URL `http://localhost:9000/scigraph/refine/reconcile/`.
12. Check the `Reconcile against no particular type` radio button.
13. Click `Start Reconciling`.
14. The recognized cell values should now be annotated with their respective classes from the pizza graph.

