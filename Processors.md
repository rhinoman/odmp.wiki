Processors are the basic building blocks of OpenDMP Dataflows.

### Common Properties

All processors have a single input (except aggregation processors).  In the case of an Ingest Processor, this is an external data source.  Other processors expect to receive as their input the output of a processor in a previous phase of the dataflow.  

### Error Handling

![Flow Error View](images/flow_error.jpg)

Erorrs appear on the UI as a red border around the offending processor.  Opening the processor up will display a banner with the error message reported from the Processor service.

## Processor Types

Following are descriptions of the OpenDMP processor types:

### Ingest

![Ingest Processor View](images/ingest_processor.jpg)

Ingest Processors are the entry point for OpenDMP Dataflows.  Various sources are supported including watch folders, S3 buckets, and more.

### Collect

![Collect Processor View](images/collect_processor.jpg)

Collect Processors serve to catalog processed data in a collection and export data to external datastores.  External datastores could be a folder on the file system, an S3 bucket, a database, etc.

### Script Processors

![Script Processor View](images/python_script_proc.jpg)

Script Processors are for using short inline scripts to transform data as it traverses the Dataflow.  As of this writing, Python and Clojure are supported.  Script Processors assume a single input as a ByteArray and should output a ByteArray.

### External Processors

![External Processor View](images/external_processor.jpg)

External Processors pass data off to an external script or program for transformation.  The specified command must accept data from standard input (stdin) and output its result to standard output (stdout).

### Plugin Processors

![Plugin Processor View](images/plugin_processor.jpg)

Plugin processors are additional external services that are wrapped in an OpenDMP-aware service and are thus better integrated into OpenDMP and more scalable (as they are completely separate processes) than the External Processor.  Plugins should be preferred over External Processors whenever possible.

### Future plans

- Aggregation Processors (take multiple inputs and produce one output)

