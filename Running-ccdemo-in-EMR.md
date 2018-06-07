### Build the flink-crawler library

    Checkout the master branch of the flink-crawler project.
    Run mvn install

This should install the flink-crawler-1.0-SNAPSHOT.jar in your local .m2 repository

### Build the ccdemo crawler jar
Checkout the master branch of the flink-crawler-ccdemo project and navigate to the crawler sub-directory.

Run `mvn package`

This should generate the ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar under the target sub-directory.

### Set up an EMR cluster
The instructions below are written with the intention of all files that are needed to be archived in S3. You may choose to directly upload the files to the EMR master node.

1. Upload ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar to s3://`<your-s3-bucket>`/ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar.
1. Upload your seed URLs to s3://`<your-s3-bucket>`/common-crawl-seed-urls.txt.
1. Log into the AWS Console using your credentials.
1. Use the EMR Console to create a cluster using the Advanced Options: 
    1. Select release 5.8.0 with just the Hadoop 2.7.3 application selected.
    1. Click Next to get to the Hardware Configuration
    	1. Ensure that your are launching into EC2-classic  (and not a VPC)
    	1. Under Node Type select 
    	    * one master node with using an m1.large instance
            * two core nodes using m1.large instances
	1. Click Next to get to the General Cluster Settings 
          * Set the Name to "ccdemo-test-cluster" 
          * Logging to: s3://`<your-s3-bucket>/<aws-logs-dir>`/ 
    1. Click Next to get to the Security Options
        * EC2 key pair: `<your key pair>`
        * verify EC2 security groups (Default ElasticMapReduce-master and ElasticMapReduce-slave) and start the cluster

### Run the job
1. (Make sure your **EMR socks proxy localhost** FoxyProxy configuration is active - see [Accessing the Yarn Flink UI in EMR via an SSH tunnel](https://github.com/ScaleUnlimited/flink-crawler/wiki/Accessing-the-Yarn-Flink-UI-in-EMR-via-an-SSH-tunnel))
1. [Launch an SSH tunnel into the master node's public IP](https://github.com/ScaleUnlimited/flink-crawler/wiki/Accessing-the-Yarn-Flink-UI-in-EMR-via-an-SSH-tunnel)
1. Display the Yarn Resource Manager UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:8088
1. Display the Hadoop HDFS NameNode UI in your browser via http://ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com:50070 (see http://docs.aws.amazon.com//emr/latest/ManagementGuide/emr-web-interfaces.html for more info)
1. Log into the master node, download & install Flink, download the ccdemo tool, download the seed URLs (or try to load them directly from S3, which doesn't yet work - note environment variables to support this code below), and then launch the flink-crawler:
    1. `ssh -i <aws_private_rsa_key> hadoop@ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com`
    1. `mkdir ccdemo`
    1. `cd ccdemo`
    1. `hadoop fs -copyToLocal s3n://<your-s3-bucket>/ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar .`
    1. `hadoop fs -copyToLocal s3n://<your-s3-bucket>/common-crawl-seed-urls.txt .`
    1. `cd ..`
    1. `wget https://archive.apache.org/dist/flink/flink-1.4.0/flink-1.4.0-bin-hadoop27-scala_2.11.tgz`
    1. `tar xzf flink-1.4.0-bin-hadoop27-scala_2.11.tgz`
    1. `cd flink-1.4.0`
    1. Edit the conf/log4j.properties file to add 

        `log4j.logger.com.scaleunlimited.flinkcrawler=DEBUG`  
        `log4j.logger.com.scaleunlimited.ccdemo=DEBUG`

    1. Edit conf/flink-conf.yaml to set `taskmanager.heap.mb: 1500`
    1. Set up the following exports 

			export HADOOP_CONF_DIR=/etc/hadoop/conf
			export AWS_ACCESS_KEY_ID=xxxxx
			export AWS_SECRET_KEY=yyyyy
			export HADOOP_CLASSPATH=`hadoop classpath`

    1. Finally run the job as  

			./bin/flink run -m yarn-cluster -yn 2 -p 1 ../ccdemo/ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar \
			-commoncrawl 2017-22 \
			-seedurls ../ccdemo/common-crawl-seed-urls.txt \
			-fetcherspertask 50 \
			-forcecrawldelay 0 \
			-maxcontentsize 300000 \
			-htmlonly \
			-nolengthen \
			-outputfile s3://su-flink-crawler/ccdemo/ccdemo-output


1. In the Resource Manager UI you should now see an Application running. Click on the ApplicationMaster link for it to see the Flink Job Manager UI

To stop the job, you can click the Cancel button on the Flink Job Manager UI and when you are done make sure to terminate the cluster.

