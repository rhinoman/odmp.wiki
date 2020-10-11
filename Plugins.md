Plugins are custom services that provide additional functionality to OpenDMP.

## Requirements

Plugins are expected to work over HTTP.  They receive data from OpenDMP and return a result which is passed to the next step in a dataflow.  A Kotlin library is provided as part of this repository - [opendmp-sdk-plugin](https://github.com/rhinoman/odmp/tree/master/opendmp-sdk-plugin), to make creating JVM-based plugins easier.  In theory, any programming language could be used as plugins operate over standard HTTP.

