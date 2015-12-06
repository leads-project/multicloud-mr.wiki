#LEADS Multi-cloud MapReduce Installation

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

    `tar xvzf vert.x-2.1.5.tar.gz vertx_home`
* add vertx script to your environment variable PATH

    `echo "export PATH=$PATH:vertx_home/bin/vertx:" >> $HOME/.bashrc`
* define where vert.x stores its modules.

   ` echo "export VERTX_MODS=$HOME/.vertx_mods >> $HOME/.bashrc" `
* Add the!following lines in /etc/security/limits.conf (requires sudo)

      `*   soft   nofile    65000`

      `*   hard   nofile    65000`

* download multi-cloud MapReduce engine [here]() and extract them into $HOME/.vertx_mods/
    `tar xvzf multicloud-mr.tar.gz $HOME/.vertx_mods/`

Now the LEADS multi-cloud MapReduce engine is ready to be deployed.

##Deploy the LEADS multi-cloud MapReduce engine
This section presents how to configure the dedicated tool for deploying the LEADS multi-cloud MapReduce engine to several machines.
The easiest and fastest way to deploy the MapReduce engine is to use the Bootstrapper tool found [here](). Bootstrapper generates the necessary configuration files for each node included in its configuration and using the password-less ssh it deploys the nodes and the RESTful webservice to all the micro-clouds. In order to deploy the LEADS multi-cloud MapReduce engine run
     `java -jar bootstrapper.jar engine_configuration.xml`
A sample configuration file is presented [here]() and the most important sections explained below.
The Bootstrapper uses XML files as a base to generate the skeleton for the component's configuration. Examples for these configurations are located [here](). The Bootstrapper reads the directory from the  section below.
     `<baseDir>/tmp/boot-conf/</baseDir>`

The Bootstrapper after it generates the component's configurations, it uploads them to each individual node. The remote directory where the configuration will be stored is defined as follows

    `<remoteDir>/tmp/</remoteDir>`

Define a working HDFS installation.

    ` <hdfs>
        <!--valid uri for the hdfs connection-->
        <uri>hdfs://uri:8020</uri>
        <!--username to be used for the hdfs -->
        <user>vagvaz</user>
        <!--default prefix used for the hdfs storage of the engine to store the jars -->
        <prefix>/user/vagvaz/</prefix>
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
This sections provides the necessary information about loading data and running a MapReduce job using the LEADS multi-cloud MapReduce engine.