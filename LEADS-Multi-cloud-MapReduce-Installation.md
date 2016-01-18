This guide provides the necessary information in order to install and use the LEADS multi-cloud MapReduce engine.As an example, we will install the multi-cloud MapReduce engine and execute a wordcount job over three clouds (hamm5, hamm6, dd1a), with 1 node each (leads-qe1, leads-qe2, leads-qe8).

###Prerequisites

* A set of linux machines
* Java 7 installed and included in the PATH environment variable
* Vert.x tool-kit version 2.1.5. [download](https://bintray.com/vertx/downloads/distribution/2.1.5)
* Multi-cloud MapReduce deployment requires a working HDFS installation for the distribution of the binary code. More information how to install and setup an HDFS cluster can be found [here](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html)
* Password-less ssh is required to deploy the multi-cloud MapReduce engine.Instructions for setting up password-less ssh for a linux machine can be found [here](http://www.linuxproblem.org/art_9.html)

###Setup Environment
The steps below must be executed at all the machines that will run the LEADS multi-cloud MapReduce engine.

* Extract vert.x tool-kit into a directory

    `tar xvzf vert.x-2.1.5.tar.gz`

     `mv vert.x-2.1.5 vertx_home`

* Add vertx script to your environment variable PATH

    `echo "export PATH=$PATH:vertx_home/bin/" >> $HOME/.bashrc`
* Define where vert.x stores its modules.

     echo "export VERTX_MODS=$HOME/.vertx_mods" >> $HOME/.bashrc
* Add the following lines in /etc/security/limits.conf (requires sudo)

      `*   soft   nofile    65000`

      `*   hard   nofile    65000`

* Download multi-cloud MapReduce engine [here](https://drive.google.com/file/d/0B00hgbgwkydVMEgtdG5tcl9RTDQ/view?usp=sharing), extract and place them into $HOME/.vertx_mods/
    `tar xvzf multicloud-mr.tar.gz`

* For every node,  the public_ip.properties file must be created that contains the public IP of the node. The file must be placed under the $HOME/.vertx_mods/conf. An example is available [here](https://github.com/leads-project/multicloud-mr/tree/master/sample-conf)

* Finally, under the same directory ($HOME/.vertx_mods/conf/) a processor.properties file must be present. This file defines certain engine configuration aspects like the combine buffer size, engine parallelism etc). A detailed example with explanation and some default values can be found [here](https://github.com/leads-project/multicloud-mr/tree/master/sample-conf)

Now the LEADS multi-cloud MapReduce engine is ready to be deployed.

##Deploying the LEADS multi-cloud MapReduce engine
The easiest and fastest way to deploy the MapReduce engine is to use the Bootstrapper tool found [here](https://drive.google.com/file/d/0B00hgbgwkydVa2E4eTR2TjB3ZTQ/view?usp=sharing). 
Bootstrapper generates the necessary configuration files for each node included in the input configuration file. Then, using the password-less ssh it deploys the engine to all nodes and the RESTful web-service to all clouds. 

In order to deploy the LEADS multi-cloud MapReduce engine, run

     
    `java -jar bootstrapper.jar engine_configuration.xml`
A sample configuration file can be found [here](https://github.com/leads-project/multicloud-mr/blob/master/leads-aux-tools/bootstrapper/default-conf/boot-configuration_new.xml); the parameters that need to be configured are explained below.
The Bootstrapper uses XML files as a base to generate the skeleton for the components' configuration. Examples for these configurations are located [here](https://github.com/leads-project/multicloud-mr/tree/master/leads-aux-tools/bootstrapper/default-conf). First,we need to define where the Bootstrapper will read this configuration.
     `<baseDir>/tmp/boot-conf/</baseDir>`

After the Bootstrapper generates the component's configurations, it uploads them to each individual node. The remote directory where the configuration will be stored is defined as follows

    <remoteDir>/tmp/</remoteDir>

Define a working HDFS installation.

    ` <hdfs>
        <!--valid uri for the hdfs connection-->
        <uri>hdfs://uri:8020</uri>
        <!--username to be used for the hdfs -->
        <user>username</user>
        <!--default prefix used for the hdfs storage of the engine to store the jars -->
        <prefix>/user/username/</prefix>
    </hdfs>

Then we need to define the clouds and the nodes inside each cloud that will be used for running the engine.Here we define 3 clouds (hamm5,hamm6,dd1a) with one node each. Mind that we also define the credentials that we are going to use,which will be explained shortly.
    
     <addresses>
        <MC name='hamm5' credentials="mycredentials">
            <node name='leads-qe1' privateIp='10.105.0.44'>5.147.254.161</node>
        </MC>
        <MC name='hamm6' credentials="mycredentials">
            <node name='leads-qe2' privateIp='10.106.0.33'>5.147.254.199</node>
        </MC>
        <MC name='dd1a' credentials="mycredentials">
            <node name='leads-qe8' privateIp='10.130.0.16'>80.156.222.4</node>
        </MC>
    </addresses>`


Then we need to configure the credentials used for password-less ssh connection to the machines. As an example, we will define one credential (named mycredentials), using a generated rsa key located in /home/ubuntu/key.rsa and username ubuntu. Multiple credentials can be defined for different clouds.

    `<!--Connection information for the password-less ssh-->
    <ssh>
        <credentials>
            <id>mycredentials</id>
            <username>ubuntu</username>
            <rsa>/home/ubuntu/key.rsa</rsa>
        </credentials>
    </ssh>`

After the execution of the Bootstrapper the LEADS multi-cloud MapReduce engine is deployed.
To stop it, we can execute the following command to every node:

      `jps | grep Start | awk {'print $1'} | xargs kill -9`

##Running a MapReduceJob
This section provides the necessary information about loading data and running a MapReduce job over the LEADS multi-cloud MapReduce engine. There are two tools that will be used in the remaining of this section:
the LineDataLoader that is used to load text files into a cache and, the MapReduceJobSubmitter that deploys a MapReduce job. Both tools are packed into one jar found [here](https://drive.google.com/file/d/0B00hgbgwkydVSG9rM2kydkNjdjA/view?usp=sharing).

###Loading Data
The LineDataLoader tool can be run using the following command:

      java -cp multicloud-mr-tools.jar data.LineDataLoader directory cache_name ensemble_string

The tool reads all the files from the input directory and puts the data into the cache named cache_name that is configured over ensemble ensemble_string. 

ensemble_string can be used to load data on more than one clouds. The string contains the list of pairs of IP addresses and ports for all Infinispan nodes participating in the Ensemble. A semicolon ‘;’ is used as a delimiter between the IP addresses inside each cloud, and ‘|’ is used as a delimiter between the clouds. For example, the following ensemble_string contains two clouds, each with two VMs: '5.147.254.199:11222;5.147.254.195:11222|80.156.73.113:11222;80.156.73.116:11222'

For example, to load the files from a directory named /tmp/data/ to a cache named testCache that runs on the the three clouds of our example, we use the following command:


      java -cp multicloud-mr-tools.jar data.LineDataLoader data/ testCache '5.147.254.161:11222|5.147.254.199:11222|80.156.222.4:11222'

###Executing MapReduce Job
The MapReduceJobSubmitter tool takes as input a properties file. A full example that deploys the wordcount job is found [here](https://github.com/leads-project/multicloud-mr/tree/master/multicloud-mr-examples) and explained below:

      #Connection information for submitting the job to a running system
      webservice-address=http://80.156.222.4

     #Information about loading data before submitting the job
      load-data=true
      data-path=/home/vagvaz/tmp2/

      #input cache name
      input-cache=testCache

      #path for the jar with the job comment this line if you already have uploaded the jar
      jar-path=multicloud_mr/multicloud-mr-examples/wordcount/target/wordcount-1.0-SNAPSHOT-jar-with-dependencies.jar

      #configuration used for the job
      configuration-path=/home/vagvaz/Projects/idea/wordcount/wordcount-conf.xml

      #job name
      job-name=wordcountJob

      #Define the classes that will be instantiated by the engine (mapper,combiner,local-reducer,reducer)
      mapper=eu.leads.processor.infinispan.operators.mapreduce.WordCountMapper
      combiner=eu.leads.processor.infinispan.operators.mapreduce.WordCountReducer
      local-reducer=eu.leads.processor.infinispan.operators.mapreduce.WordCountReducer
      reducer=eu.leads.processor.infinispan.operators.mapreduce.WordCountReducer


      #Define execution parameters
      #Define if there is a combiner to used for the job
      use-combine=true

      #define if the reduce-local phase should be run
      use-reduce-local=true

      #define if the local-reduce or federation reduce is pipelined
      pipelineLocalReduce=true
      pipelineReduce=true

      #define the clouds to be used for the job
      active-microclouds=dd1a,hamm5,hamm6

      #connection information for one point for each the cloud defined above
      dd1a=80.156.222.4
      hamm5=5.147.254.161
      hamm6=5.147.254.199

In order to deploy the job, run:

    `java -cp multicloud-mr-tools.jar eu.leads.processor.web.MapReduceJobSubmitter mapreduce.properties`
