### Build the flink-crawler library

- Checkout the master branch of the flink-crawler project. (For the demo - we actually need the **76_metrics-wrapper** branch)
- Run `mvn install`

This should install the flink-crawler-1.0-SNAPSHOT.jar in your local .m2 repository

### Build the ccdemo crawler jar  
- Checkout the master branch of the flink-crawler-ccdemo project and navigate to the crawler sub-directory
- Run `mvn package`

This should generate the **ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar** under the _target_ sub-directory. 

## Running in EC2

### Launch instance

- Log into the AWS Console and select the EC2 service link
- Under the Create Instance click Launch Instances
- Choose an AMI :  **Amazon Linux AMI 2017.09.1 (HVM), SSD Volume Type - ami-32d8124a**
- Choose an Instance Type :  **c3.4xlarge**
- Select Review and Launch
- Edit the Security groups section to use flink-ccdemo-ec2 as the security group before launching.
-- You can modify the ssh setting to only be open to your i/p for security.
-- I haven't tried this as yet - but you can also set up the instance store volumes so that we output the content of the crawl to a separate volume than the volume that has the flink setup and crawler-commons cache.

### Set up instance with components  

- First thing we need to do is ssh to the box
    - Grab the public i/p from the AWS Console for you instance and execute  
        `ssh -i <path to scaleu-shared pem> ec2-user@<public i/p>`
    - Set up Java 8  
        sudo yum install java-1.8.0
        sudo yum remove java-1.7.0-openjdk
    - Install flink 1.3.1  
        wget https://archive.apache.org/dist/flink/flink-1.3.1/flink-1.3.1-bin-hadoop27-scala_2.11.tgz
    - Update the flink config settings by modify conf/flink-conf.yaml so that  
        jobmanager.heap.mb: 2048
        taskmanager.heap.mb: 26624
        taskmanager.numberOfTaskSlots: 32
    - Create a directory for the ccdemo files  
        mkdir ccdemo
    - From another terminal window on your local machine upload the ccdemo jar  
        scp -i <path to scaleu-shared pem> <path to>/ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar /ec2-user@<public i/p>:~/ccdemo/`

TODO - fill in details for running the job
