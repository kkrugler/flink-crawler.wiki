Here are some instructions that are mostly based on [Quickstart>Start a Local Flink Cluster](https://ci.apache.org/projects/flink/flink-docs-release-1.3/quickstart/setup_quickstart.html#start-a-local-flink-cluster) on the Flink site, trying to accomplish the same thing as I was doing in EMR (see [Running flink crawler using EMR's Flink Configuration](https://github.com/ScaleUnlimited/flink-crawler/wiki/Running-flink-crawler-using-EMR's-Flink-Configuration)).

### Initial Setup

1. [Download](https://archive.apache.org/dist/flink/flink-1.3.1/flink-1.3.1-bin-hadoop27-scala_2.11.tgz) and unzip flink-1.3.1 for Hadoop 2.7/Scala 2.11 somewhere on your local workstation (e.g., to ~/Tools/flink-1.3.1/).
1. Update the `conf/flink-conf.yaml` file inside of your flink distribution directory. The `taskmanager.numberOfTaskSlots` property should be set to `10`.

### Starting Flink

1. Switch to your flink distribution directory (e.g., `cd ~/Tools/flink-1.3.1`) and run `./bin/start-local.sh` to launch Flink.
1. Point your browser at http://localhost:8081 and verify that you can see the Apache Flink Web Dashboard.

### Running flink-crawler

1. Switch directories to your flink-crawler project (e.g., `cd ~/Projects/flink-crawler`) and then run `mvn clean package` to build `./target/flink-crawler-tool-1.0-SNAPSHOT.jar`.
1. Create a set of seed URLs to crawl from (e.g., ~/Desktop/flink/seed-urls.txt or ~/Desktop/flink/common-crawl-seed-urls.txt).
1. Launch the crawler by running (from the flink distribution directory) one of these two commans:
    * normal - `./bin/flink run ~/Projects/flink-crawler/target/flink-crawler-tool-1.0-SNAPSHOT.jar -seedurls ~/Desktop/flink/seed-urls.txt -singledomain scaleunlimited.com -maxfetchers 1 -defaultcrawldelay 300000 -maxcontentsize 8000 -outputfile ~/Desktop/flink/test-content.txt`
    * Common Crawl - `./bin/flink run ~/Projects/flink-crawler/target/flink-crawler-tool-1.0-SNAPSHOT.jar -commoncrawl 2017-22 -cachedir ~/Desktop/flink/common-crawl-cache -seedurls ~/Desktop/flink/common-crawl-seed-urls.txt -maxfetchers 1 -forcecrawldelay 10 -maxcontentsize 8000 -outputfile ~/Desktop/flink/common-crawl-content.txt`
1. Assuming you don't run into timeout problems (e.g., your internet connection can't download another chunk of the Common Crawl data from S3 within the 2-minute timeout), you should see text content continuously streaming into your output file. There will be lots of output in the Task Manager logs complaining about site maps that switch protocols, etc.
1. To view logs, `cd <flink installation dir>/log/` directory, then open the most recent `flink-<username>-jobmanager-<blah>.log` file.
1. When you're done, shut down the flink environment by running: `./bin/stop-local.sh`. Sometimes this doesn't work (it will say `No jobmanager daemon to stop on host <name of your system>`). In that case you need to run `ps auxwww | grep "flink"` and see if it lists the Flink process (it will have the parameter `org.apache.flink.runtime.jobmanager.JobManager` somewhere in the command line). If that exists, run `kill -9 <pid>`.

**Note:** Flink has its own `./conf/log4j.properties`, so modify that file directly in order to control the log level, etc. (any `log4j.properties` file inside the `flink-crawler-tool-1.0-SNAPSHOT.jar` [will be ignored]((https://stackoverflow.com/documentation/apache-flink/9713/logging#t=201709201907316453204))). For example, you could add a line like this to set the logging level for our project's code to DEBUG:

`log4j.logger.com.scaleunlimited.flinkcrawler=DEBUG`
