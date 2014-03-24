The Streams YARN Client is the user facing end of the system. In consists of two parts: 1) A [Python script](https://github.com/IBMStreams/resourceManagers/blob/master/yarn/com.ibm.streams.yarn/bin/streams-on-yarn) to enable simple, centralised control, and 2) A Java class, [StreamsClient](https://github.com/IBMStreams/resourceManagers/blob/master/yarn/com.ibm.streams.yarn/src/main/java/com/ibm/streams/yarn/StreamsClient.java) -- which is also an [Apache Thrift](http://thrift.apache.org/) client, to launch the Streams Application Manager and also to communicate with it post-launch.

### streams-on-yarn binary
streams-on-yarn is a Python script that performs sanity checks on the commands, sets up environment variables and the Java classpath, and interfaces with the Streams Client.

### StreamsClient

Under Construction.