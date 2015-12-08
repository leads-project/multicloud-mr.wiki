##Prerequisites

* A set of linux machines
* Java 7 installed and included in the PATH environment variable
* Vert.x tool-kit version 2.1.5. [download](https://bintray.com/vertx/downloads/distribution/2.1.5)
* Multi-cloud MapReduce deployment requires a working HDFS Installation for the distribution of the binary code. More information how to install and setup an HDFS cluster can be found [here](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html)
* Password-less ssh is required to deploy the multi-cloud MapReduce engine.Instructions for setting up password-less ssh for a linux machine can be found [here](http://www.linuxproblem.org/art_9.html)

##Installation
This guide provides the necessary information in order to install and use the LEADS multi-cloud MapReduce engine.


###Setup Environment
The steps below must be executed to all the machines that would run the LEADS multi-cloud MapReduce engine.

* extract vert.x tool-kit into a directory

    `tar xvzf vert.x-2.1.5.tar.gz`

     `mv vert.x-2.1.5 vertx_home`

* add vertx script to your environment variable PATH

    `echo "export PATH=$PATH:vertx_home/bin/vertx:" >> $HOME/.bashrc`
* define where vert.x stores its modules.

     echo "export VERTX_MODS=$HOME/.vertx_mods" >> $HOME/.bashrc
* Add the!following lines in /etc/security/limits.conf (requires sudo)

      `*   soft   nofile    65000`

      `*   hard   nofile    65000`

* download multi-cloud MapReduce engine [here](https://drive.google.com/file/d/0B00hgbgwkydVTkxVNW1JNzFTa2c/view?usp=sharing) and extract them into $HOME/.vertx_mods/
    `tar xvzf multicloud-mr.tar.gz $HOME/.vertx_mods/`

* For every node  the public_ip.properties file must be created that contains the public ip of the node and placed under the $HOME/.vertx_mods/conf directory. An example is available [here](https://github.com/leads-project/multicloud-mr/tree/master/sample-conf)

* Finally, under the same directory ($HOME/.vertx_mods/conf/) a processor.properties file must be present. This file defines certain engine configuration aspects like the combine buffer size, engine parallelism etc). A detailed example with explanation and some default values can be found [here](https://github.com/leads-project/multicloud-mr/tree/master/sample-conf)

Now the LEADS multi-cloud MapReduce engine is ready to be deployed. Before continuing to the deploy the MapReduce engine restart the machines.

##Deploy the LEADS multi-cloud MapReduce engine
This section presents how to configure the dedicated tool for deploying the LEADS multi-cloud MapReduce engine to several machines.
The easiest and fastest way to deploy the MapReduce engine is to use the Bootstrapper tool found [here](https://drive.google.com/file/d/0B00hgbgwkydVa2E4eTR2TjB3ZTQ/view?usp=sharing). 
Bootstrapper generates the necessary configuration files for each node defined in the input configuration file and using the password-less ssh it deploys the nodes and the RESTful webservice to all the micro-clouds. In order to deploy the LEADS multi-cloud MapReduce engine run
     
    `java -jar bootstrapper.jar engine_configuration.xml`
A sample configuration file is presented [here](https://github.com/leads-project/multicloud-mr/blob/master/leads-aux-tools/bootstrapper/default-conf/boot-configuration_new.xml) and the most important sections explained below.
The Bootstrapper uses XML files as a base to generate the skeleton for the component's configuration. Examples for these configurations are located [here](https://github.com/leads-project/multicloud-mr/tree/master/leads-aux-tools/bootstrapper/default-conf). The Bootstrapper reads the directory from the  section below.
     `<baseDir>/tmp/boot-conf/</baseDir>`

The Bootstrapper after it generates the component's configurations, it uploads them to each individual node. The remote directory where the configuration will be stored is defined as follows

    `<remoteDir>/tmp/</remoteDir>`

Define a working HDFS installation.

    ` <hdfs>
        <!--valid uri for the hdfs connection-->
        <uri>hdfs://uri:8020</uri>
        <!--username to be used for the hdfs -->
        <user>username</user>
        <!--default prefix used for the hdfs storage of the engine to store the jars -->
        <prefix>/user/username/</prefix>
    </hdfs>`

The following section is used to define the various micro-clouds and the nodes used in each micro-cloud. Here we define 3 micro-clouds (hamm5,hamm6,dd1a) with one node each. Mind that we also define the credentials that we are going to use. This will be explained in the next section.
    
    ` <adresses>
        <MC name='hamm5' credentials="cloudandheat">
            <node name='leads-qe1' privateIp='10.105.0.44'>5.147.254.161</node>
        </MC>
        <MC name='hamm6' credentials="cloudandheat">
            <node name='leads-qe2' privateIp='10.106.0.33'>5.147.254.199</node>
        </MC>
        <MC name='dresden2' credentials="cloudandheat">
            <node name='leads-qe3' privateIp='10.102.0.51'>80.156.73.113</node>
        </MC>
        <MC name='dd1a' credentials="cloudandheat">
            <node name='leads-qe8' privateIp='10.130.0.16'>80.156.222.4</node>
        </MC>
    </adresses>`


The following section  configures the credentials used for connecting password-less to each machine. We define one connection type using a generated rsa key located in /home/ubuntu/key.rsa and username ubuntu

    `<!--Connection information for the password-less ssh-->
    <ssh>
        <credentials>
            <id>cloudandheat</id>
            <username>ubuntu</username>
            <rsa>/home/ubuntu/key.rsa</rsa>
        </credentials>
    </ssh>`

After the execution of the Bootstrapper the LEADS multi-cloud MapReduce engine is deployed and it can be stopped by running to every node:

      `jps | grep Start | awk {'print $1'} | xargs kill -9`

##Running a MapReduceJob
This sections provides the necessary information about loading data and running a MapReduce job using the LEADS multi-cloud MapReduce engine. There are two tools that will be used in the remaining of this section the LineDataLoader that is used to load text files into a cache and MapReduceJobSubmitter that deploys a MapReduce job. Both tools are packed into one jar found [here](https://drive.google.com/file/d/0B00hgbgwkydVSG9rM2kydkNjdjA/view?usp=sharing).

###Load Data
The LineDataLoader tool can be run using the following command:

    `java -cp multicloud-mr-tools.jar data.LineDataLoader directory cache_name ensemble_string`

The tool reads all the files from the input directory and puts the data into the cache_name using to all the micro-clouds defined by the ensemble_string. For example to load the files from a directory named data/ to a cache with the name testCache that runs on the local machine we use the following command:

    `java -cp multicloud-mr-tools.jar data.LineDataLoader data/ testCache '127.0.0.1:11222'`

ensemble_string can be used to load data on more than one micro-clouds. The string contains the list 
of pairs of IP addresses and ports for all Infinispan nodes participating in the Ensemble. A semicolon 
‘;’  is  used  as  a  delimiter  between  the  IP  addresses  inside  each  micro-cloud,  and  ‘|’  is  used  as  a delimiter between the micro-clouds. For example, the following ensemble_string contains two micro-clouds, each with two VMs:
'5.147.254.199:11222;5.147.254.195:11222|80.156.73.113:11222;80.156.73.116:11222'

###Execute MapReduce Job
The MapReduceJobSubmitter tool takes as input a properties file a full example that deploys the wordcount job is found [here](https://github.com/leads-project/multicloud-mr/tree/master/multicloud-mr-examples) and explained below:

     Connection information for submitting the job to a running system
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

      #define the microclouds to be used for the job
      active-microclouds=dd1a,dd2a,dd2c

      #connection information for ensemble for the micro-clouds defined above
      dd1a=80.156.222.4:11222
      dd2a=87.190.238.119:11222
      dd2c=87.190.239.18:11222`

In order to deploy the job run:

    `java -cp multicloud-mr-tools.jar eu.leads.processor.web.MapReduceJobSubmitter mapreduce.properties`
