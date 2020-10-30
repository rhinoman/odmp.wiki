Potentially, every OpenDMP installation could be unique.  The architecture is designed to be modular, scalable, and plug-able. so only those pieces required for your particular use case are required to be running.  

See the example docker-compose.yml in the examples/single-node for a basic stack configuration.

## Core Services

The following services are absolutely required in all cases:

- OpenDMP Dataflow service
- OpenDMP Processor service
- OpenDMP UI service
- MongoDB
- Keycloak*
- Apache Pulsar (clustered recommended for production use)
- Consul (cluster recommended for production use)
- A reverse proxy (we use HAProxy in the example) 
- At least one script runner service (OpenDMP python or clojure script runner) for script support

## Optional Services
- If S3 support is desired, either connect to AWS S3, or use a local S3 compatible object storage solution (MINIO, et al)
- Elasticsearch
- Whatever plugins you want

\* it is highly recommended to run a SQL database for Keycloak or connect to an existing Keycloak installation
