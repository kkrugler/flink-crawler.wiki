Here are some instructions that are mostly based on [Quickstart>Start a Local Flink Cluster](https://ci.apache.org/projects/flink/flink-docs-release-1.4/quickstart/setup_quickstart.html#start-a-local-flink-cluster) on the Flink site, trying to accomplish the same thing as I was doing in EMR (see [Running flink crawler using EMR's Flink Configuration](https://github.com/ScaleUnlimited/flink-crawler/wiki/Running-flink-crawler-using-EMR's-Flink-Configuration)).

### Initial Setup

1. **Note:** While we're using Flink 1.5-SNAPSHOT, you'll need to download and unzip the distribution from S3 that Schmed built from the Flink 1.5 source (at change 89d7e9c4e321e514b8a48311df9fa10533677940) on 2018-04-25 (flink-1.5-SNAPSHOT.tar.gz in bucket su-flink-crawler) somewhere on your local workstation (e.g., to `~/Tools/flink-1.5-SNAPSHOT/`).
After the official release, you'll instead navigate from the [Flink 1.5 Download page](http://flink.apache.org/downloads.html) to download and unzip flink-1.5.0 for Hadoop 2.7/Scala 2.11 somewhere on your local workstation (e.g., to `~/Tools/flink-1.5.0/`).
1. Update the `conf/flink-conf.yaml` file inside of your flink distribution directory. The `taskmanager.numberOfTaskSlots` property should be set to `10`.
1. To control logging, you need to modify the `conf/log4j.properties` file (any `log4j.properties` file inside the `flink-crawler-tool-1.0-SNAPSHOT.jar` [will be ignored](https://stackoverflow.com/documentation/apache-flink/9713/logging#t=201709201907316453204)). For example, you could add lines like:
```
# Display lots of information logged by our code.
log4j.logger.com.scaleunlimited.flinkcrawler=DEBUG

# Suppress a huge amount of debug output from the UrlLogger
log4j.logger.com.scaleunlimited.flinkcrawler.utils.UrlLogger=INFO

# Suppress the irrelevant (wrong) warnings from the Netty channel handler
log4j.logger.org.jboss.netty.channel.DefaultChannelPipeline=ERROR, file

# AWS complains about us not reading the entire input stream, even though we're
# doing a ranged get like they suggest. See https://github.com/aws/aws-sdk-java/issues/1211
log4j.logger.com.amazonaws.services.s3.internal.S3AbortableInputStream=ERROR

# HttpClient complains about cookies from bit.ly having an invalid expires date
log4j.logger.org.apache.http.client.protocol.ResponseProcessCookies=ERROR
```

### Starting Flink

1. Switch to your flink distribution directory (e.g., `cd ~/Tools/flink-1.5-SNAPSHOT`) and run `./bin/start-cluster.sh` to launch Flink.
1. Point your browser at http://localhost:8081 and verify that you can see the Apache Flink Web Dashboard.

### Running flink-crawler

1. Switch directories to your flink-crawler project (e.g., `cd ~/Projects/flink-crawler`) and then run `mvn clean package` to build `./target/flink-crawler-tool-1.0-SNAPSHOT.jar`.
1. Create a set of seed URLs to crawl from (e.g., `~/Downloads/flink-crawler/seed-urls.txt` or `~/Downloads/flink-crawler/common-crawl-seed-urls.txt`).
1. Launch the crawler by running one of these two commands (from the flink distribution directory, otherwise your job may lose its connection to the Job Manager):
    * normal - `./bin/flink run <path-to-flink-crawler>/target/flink-crawler-tool-1.0-SNAPSHOT.jar -agent <agent-name>,<agent-email>,<agent-website> -seedurls ~/Downloads/flink-crawler/seed-urls.txt -singledomain scaleunlimited.com -defaultcrawldelay 300000 -maxcontentsize 8000 -textcontentfile ~/Downloads/flink-crawler/test-content.txt`
    * Common Crawl - `./bin/flink run <path-to-flink-crawler>/flink-crawler/target/flink-crawler-tool-1.0-SNAPSHOT.jar -commoncrawl 2017-22 -cachedir ~/Downloads/flink-crawler/common-crawl-cache -seedurls ~/Downloads/flink-crawler/common-crawl-seed-urls.txt -forcecrawldelay 0 -maxcontentsize 100000 -textcontentfile ~/Downloads/flink-crawler/common-crawl-content.txt`
    * HTML only - you can add `-htmlonly` to either command above to skip files that aren't HTML.
    * Parallelism - you can add `-parallelism <n>` to increase the parallelism, but without a much bigger chunk of memory allocated for the Task Manager, it's likely you won't be able to set this to more than 2.
    * Specifying main() class - you can override the class of your main() method by adding something like `-c com.scaleunlimited.flinkcrawler.functions.TimerTool` **before** the name of your jar file.
1. Assuming you don't run into timeout problems (e.g., your internet connection can't download another chunk of the Common Crawl data from S3 within the 2-minute timeout), you should see text content continuously streaming into your output file. There will be lots of output in the Task Manager logs complaining about site maps that switch protocols, etc.
1. To view logs, `cd <flink installation dir>/log/` directory, then open the most recent `flink-<username>-taskexecutor-<blah>.log` file. This contains the output from the flink-crawler code. The `flink-<username>-taskexecutor-<blah>.out` file is usually empty, but if you force a thread dump via `kill -QUIT <pid>` then this is where the output goes.

### Stopping Flink

1. When you're done, shut down the flink environment by running `./bin/stop-cluster.sh` from inside of the flink distribution directory.
1. Sometimes this doesn't work (it will say `No jobmanager daemon to stop on host <name of your system>`). In that case you need to run `ps auxwww | grep "flink"` and see if it lists the Flink process (it will have the parameter `org.apache.flink.runtime.jobmanager.JobManager` somewhere in the command line). If that exists, run `kill -9 <pid>`.

### Typical Dev Flow

Let's assume you're running locally, and you notice issues that you'd like to address. This assumes you have three terminal windows open - one at the flink-crawler project (for building flink-crawler), one at the flink distribution (for running the flink-crawler job), and one at the flink distribution's log sub-dir (for messing with the Flink logs).

1. In the project terminal window, execute `mvn clean package`
1. In the Flink JobManager browser window, cancel the running job.
    1. http://localhost:8081/#/running-jobs
    1. Select the flink-crawler job (should be the only one)
    1. Click the "Cancel" button in the upper-right corner.
1. In the flink distribution terminal window, stop Flink by executing `./bin/stop-local.sh`
1. In the flink log files terminal window:
    1. Execute `ls`, and verify you're in the right directory and you see the expected log files.
    1. Execute `rm *.*`
1. In the flink distribution terminal window, start Flink by executing `./bin/start-local.sh`
1. Wait for the build to finish.
1. In the flink distribution terminal window, start flink-crawler as per the commands above.

I usually have the two log files (for the JobManager and the TaskManager) open in BBEdit.