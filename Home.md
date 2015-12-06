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
* extract vert.x tool-kit into a directory
    tar xvzf vert.x-2.1.5.tar.gz vertx_home
* add vertx script to your environment variable PATH
    echo "export PATH=$PATH:vertx_home/bin/vertx:" >> $HOME/.bashrc
* define where vert.x stores its modules.
    echo "export VERTX_MODS=$HOME/.vertx_mods >> $HOME/.bashrc" 
* download multi-cloud MapReduce engine [here]() or compile and install the binaries from the the following [link]()
* Add the!following lines in /etc/security/limits.conf (requires sudo) 
      **   soft   nofile    65000
      **   hard   nofile    65000


