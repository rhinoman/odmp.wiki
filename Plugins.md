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

The intent of the Kotlin/Spring/Camel SDK is to abstract away much of the above described complexity :)  Note to potential contributors: (SDKs in additional programming languages are welcome).  

Using the super simple [FFMPEG Plugin](https://github.com/rhinoman/odmp/tree/master/plugins/opendmp-ffmpeg) as an example, you should first include the opendmp.sdk depencency in your pom.xml:

```
<dependency>
    <groupId>io.opendmp.sdk</groupId>
    <artifactId>plugin</artifactId>
    <version>${opendmp.version}</version>
</dependency>
```

Your plugin will need to provide a Spring Configuration component that extends PluginConfigurationProvider.  This component is responsible for returning a PluginConfiguration object describing the config options of your plugin.  For example:

```
@Configuration
class FFMPEGConfiguration(@Autowired private val camelContext: CamelContext) : PluginConfigurationProvider {

    private val fields = mapOf(
            "command" to FieldDescription(
                    type = FieldType.STRING,
                    required = true,
                    helperText = "The command line to pass to FFMPEG"),
            "timeout" to FieldDescription(
                    type = FieldType.NUMBER,
                    required = false,
                    helperText = "The amount of time (in seconds) to wait for FFMPEG to complete"))

    @Value("\${odmp.plugin.name}")
    lateinit var pluginName: String

    override fun pluginConfiguration() = PluginConfiguration(
            serviceName = pluginName,
            displayName = "FFMPEG Processor",
            type = ProcessorType.EXTERNAL,
            fields = fields)
}
```

A plugin must also declare a component that extends OdmpProcessor.  

```
@Component
class FFMPEGProcessor : OdmpProcessor {

    val log = LoggerFactory.getLogger(javaClass)

    override fun process(exchange: Exchange) {
        val headers = exchange.getIn().headers
        val command = headers["command"].toString()
        val timeout = headers["timeout"].toString().toLong()

        log.info("Executing command $command")

        val result =
                CommandUtil.runCommand(
                        command = "ffmpeg -i - $command pipe:",
                        data = exchange.getIn().getBody(ByteArray::class.java),
                        timeoutSeconds = timeout)

        exchange.getIn().body = result
    }


}
```

As you can see, the plugin takes the input as a camel exchange and extracts properties from the header.  It then uses the CommandUtil Object from the opendmp-common library to execute a command (in this case, ffmpeg) and returns the result in the camel exchange.

