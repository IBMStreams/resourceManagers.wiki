Cluster resource managers enable multiple data intensive computing and storage frameworks to co-exist within the same cluster and share physical resources. In addition, they enable practitioners to mix different programming paradigms together to collate disparate datasets, for instance, to analyse data in motion and data at rest using a stream processing system and a batch processing system, respectively.
The predominant model to realise cluster management is via two level scheduling, wherein at the first level, the cluster manager allocates resources to each individual framework and at the second level, each framework distributes its allocation across the various jobs that it needs to execute. Examples of this type of cluster management include [Apache YARN](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html) and [Apache Mesos](http://mesos.apache.org/).
The purpose of this project is to integrate IBM InfoSphere Streams with these cluster managers. As a first step towards this goal, we currently have support for Apache YARN. 

Wiki contents:
* [Brief Introduction to YARN](https://github.com/IBMStreams/resourceManagers/wiki/Introduction-to-Apache-YARN)
* [Streams YARN Client](https://github.com/IBMStreams/resourceManagers/wiki/Streams-YARN-Client)
* [Streams Application Master](https://github.com/IBMStreams/resourceManagers/wiki/Streams-Application-Master)
* [Streams Instance Manager](https://github.com/IBMStreams/resourceManagers/wiki/Streams-Instance-Manager)
* [Streams YARN Configuration](https://github.com/IBMStreams/resourceManagers/wiki/Streams-YARN-Configuration)
* [Streams YARN JavaDocs](https://github.com/IBMStreams/resourceManagers/wiki/Streams-YARN-JavaDocs)