SciGraph serializes graph query results (from /graph resources or dynamic queries) in myriad formats. The response can be adjusted by either:

* Setting the desired MIME type in the HTTP **"Accept"** header.
* Adding the appropriate suffix to the URL (ie http://example.org/graph/ID_123.json).

| Parent Type | MIME Type                 | Suffix    | Details
|-------------|---------------------------|-----------|----------------------
| JSON        | application/json          | .json     | [The default BBOP.js format](https://github.com/berkeleybop/bbop-js/wiki/Graph)
| JSON        | application/json          | .jsonp    | A JSONP wrapper around the default JSON response
| JSON        | application/graphson      | .graphson | An alternative [JSON graph format](https://github.com/tinkerpop/blueprints/wiki/GraphSON-Reader-and-Writer-Library)
| XML         | application/xml           | .xml      | Defaults to the graphml format below
| XML         | application/graphml+xml   | .graphml  | The [GraphML format](http://graphml.graphdrawing.org/)
| XML         | application/xgmml         | .gr       | Cytoscape's [xgmml format](http://wiki.cytoscape.org/XGMML)
| TEXT        | text/gml                  | .gml      | [Graph Modelling Language](https://en.wikipedia.org/wiki/Graph_Modelling_Language)
| TEXT        | text/csv                  | .csv      | Comma Separated Values
| TEXT        | text/tab-separated-values | .tsv      | Tab Separated Values
| IMAGE       | image/jpeg                | .jpg      | JPEG Image (**CAUTION**: not suitable for large graph visualization)
| IMAGE       | image/png                 | .png      | PNG Image (**CAUTION**: not suitable for large graph visualization)


