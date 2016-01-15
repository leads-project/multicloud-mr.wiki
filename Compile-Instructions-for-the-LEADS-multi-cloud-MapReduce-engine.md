If you need to compile the multi-cloud MapReduce engine, please follow the instructions below for compiling the multi-cloud MapReduce engine. Notice that you can also use the pre-compiled binaries, found [here](https://github.com/leads-project/multicloud-mr/wiki/LEADS-Multi-cloud-MapReduce-Installation)
##Prerequisites

* JDK 7 installed and included in the PATH environment variable
* maven version >= 3.3.3
* [LEADS Infinispan](https://github.com/leads-project/Leads-infinispan) installed in the local maven repository 


##Build Instructions
* Clone the code from the github repository
    
    `git clone https://github.com/leads-project/multicloud-mr.git`

* Build and install in the local maven repository

    `mvn clean compile package install -DskipTests`

* Put the binaries into a directory. In the following example we copy all the modules to the .vertx_mods folder of our home directory.
   `./copy_modules.sh $HOME/.vertx_mods`

* Create a fat-jar for the Bootstrapper tool
    
     `cd leads-aux-tools/bootstrapper/
      mvn package assembly:single -DskipTests`

After the execution in the target sub-folder  there will be a jar named bootstrapper-1.0-SNAPSHOT-jar-with-dependencies.jar

* Create a fat-jar for the MapReduce tools (LineDataLoader,MapReduceJobSubmitter)
    
    `cd webservice-client-library/
     mvn package assembly:single -DskipTests`

After the execution in the target sub-folder  there will be a jar named webservice-client-library-1.0-SNAPSHOT-jar-with-dependencies.jar

* Create a fat-jar for the wordcount example

      cd multicloud-mr-examples/wordcount

      mvn package assembly:single -DskipTests

To Deploy and use the LEADS multi-cloud MapReduce engine you can use the instructions [here](https://github.com/leads-project/multicloud-mr/wiki/LEADS-Multi-cloud-MapReduce-Installation), but instead of downloading the pre-compiled binaries and tools you can use the files you have just created.

    