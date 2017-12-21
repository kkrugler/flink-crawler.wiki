**Note:** The [AWS EMR configuration](http://docs.aws.amazon.com/ElasticMapReduce/latest/ReleaseGuide/emr-flink.html) now supports Flink 1.3.1, so take a look at [Running flink crawler using EMR's Flink Configuration](https://github.com/ScaleUnlimited/flink-crawler/wiki/Running-flink-crawler-using-EMR's-Flink-Configuration) to try doing that instead.

These are just some random notes I made when I was trying to do this the first time. They're going to need plenty of cleanup.

Note - the notes below are for Flink 1.3.1, so make sure to update the references to 1.3.1 to the latest version that we are using. And use the latest EMR release that supports the version of Flink you are targetting.

1. Use the AWS@ScaleUnlimited.com account to log into the AWS Console.
1. Run mvn package to build ./target/flink-crawler-tool-1.0-SNAPSHOT.jar.
1. Upload ./target/flink-crawler-tool-1.0-SNAPSHOT.jar to s3://su-flink-crawler/flink-crawler-tool-1.0-SNAPSHOT.jar.
1. Upload your seed URLs to s3://su-flink-crawler/seed-urls.txt.
1. Use the EMR Console to create a cluster: 
    1. Cluster name: Test flink-crawler.
    1. logging to: s3://**su-flink-crawler/**aws-logs-113058476935-us-east-1/elasticmapreduce/
    1. Launch mode: Cluster
    1. Vendor: Amazon
    1. Release: emr-5.8.0
    1. Applications: Core Hadoop
    1. Instance type: m1.large (1 master and 2 core nodes)
    1. EC2 key pair: scaleu-shared
    1. Permissions: Default (default IAM roles, EMR_DefultRole and EMR_EC2_DefaultRole)
1. (Download flink-1.3.1-bin-hadoop27-scala_2.10.tgz to your local drive using the [Flink Downloads](http://flink.apache.org/downloads.html#binaries) page.)
1. (Upload flink-1.3.1-bin-hadoop27-scala_2.10.tgz to s3://su-flink-crawler/flink-1.3.1-bin-hadoop27-scala_2.10.tgz.)
1. (Make sure your **EMR socks proxy localhost** FoxyProxy configuration is active - see [Accessing the Yarn Flink UI in EMR via an SSH tunnel](https://github.com/ScaleUnlimited/flink-crawler/wiki/Accessing-the-Yarn-Flink-UI-in-EMR-via-an-SSH-tunnel))
1. [Launch an SSH tunnel into the master node's public IP](https://github.com/ScaleUnlimited/flink-crawler/wiki/Accessing-the-Yarn-Flink-UI-in-EMR-via-an-SSH-tunnel)
1. Display the Yarn Resource Manager UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:8088
1. Display the Hadoop HDFS NameNode UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:50070 (see http://docs.aws.amazon.com//emr/latest/ManagementGuide/emr-web-interfaces.html for more info)
1. Log into the master node, download & install Flink, download the crawler, download the seed URLs (or try to load them directly from S3, which doesn't yet work - note environment variables to support this code below), and then launch the flink-crawler:
    1. ssh -i ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared hadoop@ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com
    1. hadoop fs -copyToLocal s3n://su-flink-crawler/flink-1.3.1-bin-hadoop27-scala_2.10.tgz .
    1. tar xzf flink-1.3.1-bin-hadoop27-scala_2.10.tgz
    1. cd flink-1.3.1
    1. export HADOOP_CONF_DIR=/etc/hadoop/conf
    1. hadoop fs -copyToLocal s3n://su-flink-crawler/flink-crawler-tool-1.0-SNAPSHOT.jar .
    1. export AWS_ACCESS_KEY_ID=xxxxx
    1. export AWS_SECRET_KEY=yyyyy
    1. hadoop fs -copyToLocal s3n://su-flink-crawler/seed-urls.txt .
    1. bin/flink run -m yarn-cluster -yn 2 -p 4 flink-crawler-tool-1.0-SNAPSHOT.jar -seedurls seed-urls.txt -singledomain scaleunlimited.com -defaultcrawldelay 300000 -maxcontentsize 8000
1. In the Resource Manager UI you should now see an Application running. Click on the ApplicationMaster link for it to see the Flink Job Manager UI

**Note:** [Flink has its own config/log4j.properties](https://stackoverflow.com/documentation/apache-flink/9713/logging#t=201709201907316453204), so modify that file directly in order to control the log level, etc. (i.e., any log4j.properties file in flink-crawler-tool-1.0-SNAPSHOT.jar will be ignored.)