Plugins are custom services that provide additional functionality to OpenDMP.

## Basic Requirements

Plugins are expected to work over HTTP.  They receive data from OpenDMP and return a result which is passed to the next step in a dataflow.  A Kotlin library is provided as part of this repository - [opendmp-sdk-plugin](https://github.com/rhinoman/odmp/tree/master/opendmp-sdk-plugin), to make creating JVM-based plugins easier.  In theory, any programming language could be used as plugins operate over standard HTTP.

### Endpoints

A plugin must expose 2 RESTful endpoints `GET /config` and `POST /process`

#### Config

The config endpoint returns a configuration description that it is utilized by OpenDMP to create a user input form in the UI.
An example configuration would have the format:

```
{
  "opendmp-ffmpeg-plugin":{
    "serviceName":"opendmp-ffmpeg-plugin",
    "displayName":"FFMPEG Processor",
    "type":"EXTERNAL",
    "fields":{
      "command":{
        "type":"STRING",
        "required":true,
        "helperText":"The command line to pass to FFMPEG",
        "options":null,
        "properties":null
      },
      "timeout":{
        "type":"NUMBER",
        "required":false,
        "helperText":"The amount of time (in seconds) to wait for FFMPEG to complete",
        "options":null,
        "properties":null
      }
    }
  }
}
```

#### Process

The `/process` endpoint expects binary data as its request body.  The URL will also include a query string with a single argument, properties - `/process?properties=xyz`.  The properties value is a Base64 URL-safe encoded string (see [RFC4648](https://tools.ietf.org/html/rfc4648#section-5)) that contains field information in key/value format.

### Service Registry

OpenDMP uses [Consul](https://www.hashicorp.com/products/consul) as its service registry.  To be seen by OpenDMP, a plugin must register itself with the Consul cluster running as part of the OpenDMP installation.  

Additionally, the Dataflow service will need to know what plugins to allow users to configure.  The ODMP_PLUGINS_ENABLED environment variable should contain a comma separated list of plugin service names.

## Using opendmp-sdk-plugin

The intent of the Kotlin SDK is to abstract away much of the above described complexity :)  Note to potential contributors: (SDKs in additional programming languages are welcome).  
