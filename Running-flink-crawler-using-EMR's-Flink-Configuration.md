Amazon EMR now supports Flink 1.3.1.

These are just some random notes I made when I was trying to do this the first time. They're going to need plenty of cleanup.

1. Use the AWS@ScaleUnlimited.com account to log into the AWS Console.
1. Run `mvn package` to build `./target/flink-crawler-tool-1.0-SNAPSHOT.jar`.
1. Upload `./target/flink-crawler-tool-1.0-SNAPSHOT.jar` to `s3://su-flink-crawler/<your GitHub username>/flink-crawler-tool-1.0-SNAPSHOT.jar`. By using your GitHub username, we avoid collisions in S3.
1. Upload your seed URLs to `s3://su-flink-crawler/<your GitHub username>/seed-urls.txt`.
1. Use the EMR Console to create a cluster: 
    1. (**Note:** It's also possible to clone a previously created cluster, saving you lots of typing!)
    1. Click the **Create cluster** button
    1. Click the **Go to advanced options** link near the top of the **Create Cluster - Quick Options** page
    1. Release: emr-5.8.0
    1. Select the Flink 1.3.1 check box
    1. **Select Custom JAR** from the **Step type** menu under **Add steps (optional)** and click the **Configure** button:
        1. Name: `Install flink-crawler`
        1. JAR location: `command-runner.jar`
        1. Arguments: `aws s3 cp s3://su-flink-crawler/<your GitHub username>/flink-crawler-tool-1.0-SNAPSHOT.jar /home/hadoop`
        1. Action on failure: Cancel and wait
    1. (Note: I'm going to try to get S3 credentials working soon, so that the crawler can load the seed URLs directly from S3, but for now:) **Select Custom JAR** from the **Step type** menu under **Add steps (optional)** and click the **Configure** button:
        1. Name: Install seed URLs
        1. JAR location: `command-runner.jar`
        1. Arguments: `aws s3 cp s3://su-flink-crawler/<your GitHub username>/seed-urls.txt /home/hadoop`
        1. Arguments if running in Common Crawl mode: `aws s3 cp s3://su-flink-crawler/<your GitHub username>/common-crawl-seed-urls.txt /home/hadoop`
        1. Action on failure: Cancel and wait
    1. **Select Custom JAR** from the **Step type** menu under **Add steps (optional)** and click the **Configure** button:
        1. Name: `Run flink-crawler`
        1. JAR location: `command-runner.jar`
        1. Arguments: `flink run -m yarn-cluster -yn 2 -p 4 /home/hadoop/flink-crawler-tool-1.0-SNAPSHOT.jar -seedurls /home/hadoop/seed-urls.txt -singledomain scaleunlimited.com -defaultcrawldelay 300000 -maxcontentsize 8000`
        1. Arguments if reading seed list directly from S3: `flink run -m yarn-cluster -yn 2 -p 4 /home/hadoop/flink-crawler-tool-1.0-SNAPSHOT.jar -seedurls s3://su-flink-crawler/<your GitHub username>/seed-urls.txt -singledomain scaleunlimited.com -defaultcrawldelay 300000 -maxcontentsize 8000`
        1. Arguments if running in Common Crawl mode: `flink run -m yarn-cluster -yn 2 -p 4 /home/hadoop/flink-crawler-tool-1.0-SNAPSHOT.jar -commoncrawl 2017-22 -cachedir /home/hadoop/common-crawl-cache -seedurls /home/hadoop/common-crawl-seed-urls.txt -forcecrawldelay 10 -maxcontentsize 8000`
        1. Action on failure: Continue
    1. Instance group configuration: Uniform instance groups
    1. Network: Launch into EC2-Classic
    1. EC2 availability zone: No preference
    1. Configure one m1.large Master node and two m1.large Core nodes
    1. Cluster name: Test flink-crawler
    1. Logging to: s3://**su-flink-crawler/**aws-logs-113058476935-us-east-1/elasticmapreduce/
    1. Disable **Termination Protection**
    1. Scale down behavior: Terminate at instance hour
    1. EC2 key pair: scaleu-shared
    1. Permissions: Default (default IAM roles, EMR_DefultRole and EMR_EC2_DefaultRole
1. Set up a Manual FoxyProxy configuration to redirect EC2 host URLs to port 8157 on localhost
    1. (Install FoxyProxy)
    1. Select Tools>FoxyProxy Standard>Options
    1. Click the **Add New Proxy** button
    1. General tab:
        1. Proxy Name: EMR SOCKS proxy
        1. Make sure **Enabled** and **Perform remote DNS lookups on hostnames loading through this proxy** are selected
    1. Proxy Details tab:
        1. Select Manual Proxy Configuration
        1. Server or IP Address: localhost
        1. Port: 8157
        1. Select SOCKS proxy (SOCKS v5)
    1. URL Patterns tab:
        1. Click the **Import** button and use navigate to ./docs/emr-foxyproxy-patterns.json
        1. Click the **OK** button
    1. Click the **Close** button
1. Once the **Master public DNS** appears (and the instances are provisioned and bootstrapped, which appears to take ~15 minutes, and the EMR console seems to require a complete page reload in order to display the current status properly), use that and your local copy of the scaleu-shared keypair file (which should be accessible only to its owner) to set up an SSH tunnel in a separate Terminal window:
    1. (chmod 0600 ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared)
    1. ssh -i ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared -N -D 8157 hadoop@ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com
1. Display the Yarn Resource Manager UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:8088
1. Display the Hadoop HDFS NameNode UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:50070 (see http://docs.aws.amazon.com//emr/latest/ManagementGuide/emr-web-interfaces.html for more info)
1. In the Resource Manager UI you should now see an Application running. Click on the ApplicationMaster link for it to see the Flink Job Manager UI

**Note:** Failures in the main program typically result in the Yarn application getting terminated, so the logs available via the Yarn Resource Manager's Application History won't provide much information. Instead, wait for the stderr link to appear in the Log files column of the Run flink-crawler step (Steps tab of the EMR AWS Console's Clusters > Cluster:Test flink-crawler window), and review this log file for the stack trace describing the problem.

**Note:** Even if things don't work out, you can still try again using the same cluster:

1. (In the EMR console, you should see "Cluster: Test flink-crawler".)
1. (Upload a fixed version of flink-crawler-tool-1.0-SNAPSHOT.jar s3://su-flink-crawler/flink-crawler-tool-1.0-SNAPSHOT.jar.)
1. Click the **Steps** tab and clone (both the **Install flink-crawler** and) the **Run flink-crawler** step(s).   

**Note:** You can even clone the entire cluster definition (e.g., on some later date). Go ahead and have it include all steps, but go through and delete any duplicate steps (that were created by cloning steps - see above) before you actually launch the cluster.                                                                       

**Note:** [Flink has its own config/log4j.properties](https://stackoverflow.com/documentation/apache-flink/9713/logging#t=201709201907316453204), so modify that file directly in order to control the log level, etc. (i.e., any log4j.properties file in flink-crawler-tool-1.0-SNAPSHOT.jar will be ignored.)