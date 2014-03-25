The [configuration file](https://github.com/IBMStreams/resourceManagers/blob/master/yarn/com.ibm.streams.yarn/conf/streams-on-yarn-sample.xml) which needs to be present in the user's home directly contains various control knobs for the user to adjust. These are:

* `streams.yarn.am.port`: Thrift port for the Streams Application Master (StreamsAM)
* `streams.yarn.am.cpu`: The number of CPUs for StreamsAM container