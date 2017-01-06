Below is the topology we've currently got. Some notes:

* The number after the operation name is the degree of parallelism.
* If an edge is labeled "FORWARD", then the next operation is run in the same JVM (pipelined)
* If an edge is labeled "HASH", the data is broadcast to the next task using a hash of the key (typically the PLD).
* If an edge is labeled "ITERATION", it's not actually a stream, but rather the connection of data via an iteration. But you can think of it as being the same as a "FORWARD".
* There's one true source, which is the seed URLs.
* There's also an iteration source that feeds new URLs (from outlinks) into that same processing stream.
* And another iteration source that feeds processed URLs back to the crawl DB to update its state.
* And one true sink, which is for fetched content.

![](https://github.com/ScaleUnlimited/flink-crawler/raw/master/docs/CrawlTopology.png)

