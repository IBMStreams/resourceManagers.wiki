Cluster resource managers enable multiple data intensive computing and storage frameworks to co-exist within the same cluster and share physical resources. In addition, they enable practitioners to mix different programming paradigms together to collate disparate datasets, for instance, to analyse data in motion and data at rest using a stream processing system and a batch processing system, respectively.
The predominant model to realise cluster management is via two level scheduling, wherein at the first level, the cluster manager allocates resources to each individual framework and at the second level, each framework distributes its allocation across the various jobs that it needs to execute. Examples of this type of cluster management include [Apache YARN](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html) and [Apache Mesos](http://mesos.apache.org/).
The purpose of this project is to integrate IBM InfoSphere Streams with these cluster managers. As a first step towards this goal, we currently have support for Apache YARN. 

Wiki contents:
* [Brief Introduction to YARN](https://github.com/IBMStreams/resourceManagers/wiki/Introduction-to-Apache-YARN)
* [Yarn support for Steams 3.2](https://github.com/IBMStreams/resourceManagers/wiki/Yarn-Support-for-Streams-3.2)
* [Yarn support for latest version of Streams](https://github.com/IBMStreams/resourceManagers/wiki/Yarn-Support-for-current-version-of-Streams)
