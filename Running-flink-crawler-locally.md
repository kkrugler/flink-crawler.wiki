Here are some instructions that are mostly based on [Quickstart>Start a Local Flink Cluster](https://ci.apache.org/projects/flink/flink-docs-release-1.3/quickstart/setup_quickstart.html#start-a-local-flink-cluster) on the Flink site, trying to accomplish the same thing as I was doing in EMR (see [Running flink crawler using EMR's Flink 1.2.0 Configuration](https://github.com/ScaleUnlimited/flink-crawler/wiki/Running-flink-crawler-using-EMR's-Flink-1.2.0-Configuration)).

1. Install flink-1.2.1 somewhere, either building it yourself or stealing it from someone who has already done so for the Mac OS X.
1. Switch directories to your flink-crawler project (e.g., `cd ~/Projects/flink-crawler`) and then run `mvn package` to build ./target/flink-crawler-1.0-SNAPSHOT.jar.
1. Switch back to your flink-1.2.1 distribution directory (e.g., `cd ~/Projects/flink-1.2.1/build-target`) and run `./bin/start-local.sh` to launch Flink.
1. Point your browser at http://localhost:8081 and verify that you can see the Apache Flink Web Dashboard.
1. Create a set of seed URLs to crawl from (e.g., ~/Desktop/flink/seed-urls.txt or ~/Desktop/flink/common-crawl-seed-urls.txt).
1. Launch the crawler by running: `./bin/flink run ~/Projects/flink-crawler/target/flink-crawler-1.0-SNAPSHOT.jar -seedurls ~/Desktop/flink/seed-urls.txt -singledomain scaleunlimited.com -defaultcrawldelay 300000 -maxcontentsize 8000 -maxwaittime 60000 -outputfile ~/Desktop/flink/test-content.txt`
1. Or, launch it in Common Crawl mode by running: `./bin/flink run ~/Projects/flink-crawler/target/flink-crawler-1.0-SNAPSHOT.jar -seedurls ~/Desktop/flink/common-crawl-seed-urls.txt -forcecrawldelay 10 -maxcontentsize 8000 -maxwaittime 120000 -outputfile ~/Desktop/flink/common-crawl-content.txt`
