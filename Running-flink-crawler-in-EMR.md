These are just some random notes I made when I was trying to do this the first time. They're going to need plenty of cleanup.

1. Use the AWS@ScaleUnlimited.com account to log into the AWS Console.
1. Run mvn package to build ./target/flink-crawler-1.0-SNAPSHOT.jar.
1. Upload ./target/flink-crawler-1.0-SNAPSHOT.jar to s3://su-flink-crawler/flink-crawler-1.0-SNAPSHOT.jar.
1. Use the EMR Console to create a cluster, 
    1. logging to: s3://su-flink-crawler/aws-logs-113058476935-us-east-1/elasticmapreduce/
    1. Launch mode: Cluster
    1. Release: emr-5.3.1
    1. Applications: Core Hadoop
    1. Instance type: m1.large (1 master and 2 core nodes)
    1. EC2 key pair: scaleu-shared
    1. Permissions: Default (default IAM roles, EMR_DefultRole and EMR_EC2_DefaultRole)
1. (At this point I ran into trouble, since I was unable to download the Flink 1.2 binary, which I had planned to upload to s3://su-flink-crawler as well.)