We can use both pure synthetic data, and the web graphs from real crawls, to create a fake fetcher for testing flink-crawler without actually making HTTP requests.

This page captures some of the ideas and references.

 * WebGraph - http://law.di.unimi.it/ is the top page, http://webgraph.di.unimi.it/ has more specifics. There's a list of available datasets [here](http://law.di.unimi.it/datasets.php).
 * [WDC](http://webdatacommons.org/), aka web data commons - they publish a large/current web graph in the WebGraph format. See http://webdatacommons.org/hyperlinkgraph/index.html#toc3.

There's an interesting paper - [The Graph Structure in the Web -- Analyzed on Different Aggregation Levels](http://www.webscience-journal.net/webscience/article/view/11).

TOne of the WebGraph datasets is called [CNR](http://law.di.unimi.it/webdata/cnr-2000/), and covers about 350K pages from Italian domains. Like most "real" WebGraph datasets, it uses the [BVGraph](http://webgraph.di.unimi.it/docs/it/unimi/dsi/webgraph/BVGraph.html) format.

To use a WebGraph dataset, we typically need the *.properties file (contains info like the classname to use when unpacking the data), the .graph file (has the actual graph), and the *.lmap file. The lmap file contains two-way mapping between node names (URLs) and node ids, which are what's stored in the .graph file. This data should be used with a [StringMap](http://dsiutils.di.unimi.it/docs/it/unimi/dsi/util/StringMap.html); see the [tutorial](http://law.di.unimi.it/tutorial.php) for more details.