### Build the flink-crawler library

- Checkout the master branch of the flink-crawler project. 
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
    + You can modify the ssh setting to only be open to your i/p for security.
- Add Storage
    + Add the available two instance store volumes (`Instance Store 0` and `Instance Store 1`)
- When launching you will be prompted to select the key-pair - select the existing `scaleu-shared` keypair

### Set up instance with components  

- First thing we need to do is ssh to the box
	+ Grab the public i/p from the AWS Console for you instance and execute  

        `ssh -i <path to aws pem key> ec2-user@<public i/p>`
        
	+ Set up Java 8 

			sudo yum install java-1.8.0
			sudo yum remove java-1.7.0-openjdk
		
	+ Install flink 1.4.0  
	

			wget https://archive.apache.org/dist/flink/flink-1.4.0/flink-1.4.0-bin-hadoop27-scala_2.11.tgz
			tar -xvf flink-1.4.0-bin-hadoop27-scala_2.11.tgz
		

	+ Update the flink config settings by modify `flink-1.4.4/conf/flink-conf.yaml` so that  

			jobmanager.heap.mb: 2048  
			taskmanager.heap.mb: 26624  
			taskmanager.numberOfTaskSlots: 32  
		

	
	+ Create a directory for the ccdemo files and the seed urls file 

			mkdir ccdemo
			cd ccdemo 
			echo https://fa.wikipedia.org/ > common-crawl-seed-urls.txt


- From another terminal window on your local machine upload the ccdemo jar  

	`scp -i <path to aws pem key> <path to>/ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar ec2-user@<public i/p>:~/ccdemo/`


## Running the ccdemo tool

- Start up flink


			cd ~/flink-1.4.0
			./bin/start-local.sh

	
You can verify this by pointing your browser to `<public-ip-of-ec2-instance>:8081`

- Execute the job

`
	./bin/flink run ../ccdemo/ccdemo-flink-crawler-tool-1.0-SNAPSHOT.jar -commoncrawl 2017-22 -cachedir ../ccdemo/common-crawl-cache -seedurls ../ccdemo/common-crawl-seed-urls.txt -maxfetchers 10 -maxthreads 20 -forcecrawldelay 0 -parallelism 4 -maxcontentsize 300000 -outputfile ../ccdemo/ccdemo-content
`
  
You can stop the job by clicking Cancel in the Flink dashboard.  

To stop Flink execute `./bin/stop-local.sh`


