Following are descriptions of the OpenDMP processor types

### Ingest
Ingest Processors are the entry point for OpenDMP Dataflows.  Various sources are supported including watch folders, S3 buckets, and more.

### Collect
Collect Processors serve to catalog processed data in a collection and export data to external datastores.  External datastores could be a folder on the file system, an S3 bucket, a database, etc.

### Script Processors

![Script Processor View](images/python_script_proc.jpg)

Script Processors are for using short inline scripts to transform data as it traverses the Dataflow.  As of this writing, Python and Clojure are supported.  Script Processors assume a single input as a ByteArray and should output a ByteArray.

### External Processors

![External Processor View](images/external_processor.jpg)

External Processors pass data off to an external script or program for transformation.  The specified command must accept data from standard input (stdin) and output its result to standard output (stdout).

### Aggregation Processors
Aggregation processors take multiple inputs and combine them into a single output.  This processor type is currently under development.

### Plugin Processors (future planned)
Plugin processors are additional external services that are wrapped in a OpenDMP-aware service and are thus better integrated into OpenDMP than the External Processor