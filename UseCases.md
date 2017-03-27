## Use Case Of NPL Clusters
The NPL Cluster is for general purpose NPL-process and resource management(IP:port) on dynamic clusters. 

Below are some real world use cases from our clients' requests: 
- NPL CAD server render farm. Each process usually takes several minutes and return the results via HTTP.
- Temporary game servers for grid (as used in http://ps.16.com):  the server resources are provided to the end user (the end user connect directly to it). When there are no more users on a server, it releases the resource. 

## References

look at `mesos + marathon+ chronos`
