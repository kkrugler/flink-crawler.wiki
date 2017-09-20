**Note:** Apparently, the [AWS EMR configuration](http://docs.aws.amazon.com/ElasticMapReduce/latest/ReleaseGuide/emr-flink.html) now supports Flink 1.2.0, so I created a [Running flink crawler using EMR's Flink 1.2.0 Configuration](https://github.com/ScaleUnlimited/flink-crawler/wiki/Running-flink-crawler-using-EMR's-Flink-1.2.0-Configuration) to try doing that instead.

These are just some random notes I made when I was trying to do this the first time. They're going to need plenty of cleanup.

1. Use the AWS@ScaleUnlimited.com account to log into the AWS Console.
1. Run mvn package to build ./target/flink-crawler-1.0-SNAPSHOT.jar.
1. Upload ./target/flink-crawler-1.0-SNAPSHOT.jar to s3://su-flink-crawler/flink-crawler-1.0-SNAPSHOT.jar.
1. Upload your seed URLs to s3://su-flink-crawler/seed-urls.txt.
1. Use the EMR Console to create a cluster: 
    1. Cluster name: Test flink-crawler.
    1. logging to: s3://**su-flink-crawler/**aws-logs-113058476935-us-east-1/elasticmapreduce/
    1. Launch mode: Cluster
    1. Vendor: Amazon
    1. Release: emr-5.3.1
    1. Applications: Core Hadoop
    1. Instance type: m1.large (1 master and 2 core nodes)
    1. EC2 key pair: scaleu-shared
    1. Permissions: Default (default IAM roles, EMR_DefultRole and EMR_EC2_DefaultRole)
1. (Download flink-1.2.0-bin-hadoop27-scala_2.11.tgz to your local drive using the [Flink Downloads](http://flink.apache.org/downloads.html#binaries) page.)
1. (Upload flink-1.2.0-bin-hadoop27-scala_2.11.tgz to s3://su-flink-crawler/flink-1.2.0-bin-hadoop27-scala_2.11.tgz.)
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
1. Once the **Master public DNS** appears (and the instances are provisioned and bootstrapped), use that and your local copy of the scaleu-shared keypair file (which should be accessible only to its owner) to set up an SSH tunnel in a separate Terminal window:
    1. (chmod 0600 ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared)
    1. ssh -i ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared -N -D 8157 hadoop@ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com
1. Display the Yarn Resource Manager UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:8088
1. Display the Hadoop HDFS NameNode UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:50070 (see http://docs.aws.amazon.com//emr/latest/ManagementGuide/emr-web-interfaces.html for more info)
1. Log into the master node, download & install Flink, download the crawler, download the seed URLs (or try to load them directly from S3, which doesn't yet work - note environment variables to support this code below), and then launch the flink-crawler:
    1. ssh -i ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared hadoop@ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com
    1. hadoop fs -copyToLocal s3n://su-flink-crawler/flink-1.2.0-bin-hadoop27-scala_2.11.tgz .
    1. tar xzf flink-1.2.0-bin-hadoop27-scala_2.11.tgz
    1. cd flink-1.2.0
    1. export HADOOP_CONF_DIR=/etc/hadoop/conf
    1. hadoop fs -copyToLocal s3n://su-flink-crawler/flink-crawler-1.0-SNAPSHOT.jar .
    1. export AWS_ACCESS_KEY_ID=xxxxx
    1. export AWS_SECRET_KEY=yyyyy
    1. hadoop fs -copyToLocal s3n://su-flink-crawler/seed-urls.txt .
    1. bin/flink run -m yarn-cluster -yn 2 -p 4 flink-crawler-1.0-SNAPSHOT.jar -seedurls seed-urls.txt -singledomain scaleunlimited.com -defaultcrawldelay 300000 -maxcontentsize 8000 -maxwaittime 60000
1. In the Resource Manager UI you should now see an Application running. Click on the ApplicationMaster link for it to see the Flink Job Manager UI

**Note:** [Flink has its own config/log4j.properties](https://stackoverflow.com/documentation/apache-flink/9713/logging#t=201709201907316453204), so that's the file you'll need to modify (or leverage) in order to control the log level, etc. One way to set the default log level is to set the log4j.rootLogger System Property (which the default Flink log4.properties honors), by adding a JVM parameter to the ${JVM_ARGS} shell variable and exporting it to the flink script (e.g., `export JVM_ARGS=-Dlog4j.rootLogger=DEBUG,file"`).