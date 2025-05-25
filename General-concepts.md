# Scalability

**Scalability** is the capability of a system to efficiently handle increasing load by adding resources,
such as server instances or processing power, without a significant drop in performance or availability.

## Scaling
**Scaling** is the process of adjusting resources to meet the demands of a system.

### Vertical Scaling (Scale up)
Adding more resources (CPU, RAM) to an existing server.

### Horizontal Scaling (Scale out)
Distributing the load across multiple servers or instances.

### Trade-offs
When choosing between vertical and horizontal scaling, consider the following trade-offs:

| Vertical Scaling (Scale up)                               | Horizontal Scaling (Scale out) |
|-----------------------------------------------------------|--------------------------------|
| Simplicity and ease of implementation                     | More complex to implement and manage |
| Limited scalability and potential single point of failure | Unlimited scalability and fault tolerance |
| Higher cost for hardware upgrades                         | Cost-effective as it uses multiple servers |
| Reduced latency and easier data consistency               | Increased network latency and complexity in maintaining data consistency |
| Easier to manage and monitor                              | Requires load balancing and monitoring tools |

## Performance
**Performance** refers to how fast and efficiently a system can process requests, execute tasks, and deliver results. 
Performance can be measured by different metrics, such as latency, throughput, and resource utilization.

### Latency vs Throughput vs Resource Utilization

| Latency                        | Throughput                                                     | Resource Utilization |
|--------------------------------|----------------------------------------------------------------|----------------------|
| Time to process single request | How many requests the system can process in a given time frame | CPU, memory, and other resources used |

## Scalability vs Performance

| Scalability                                                  | Performance                                        |
|--------------------------------------------------------------|----------------------------------------------------|
| How well the system maintains performance as demand grows    | How fast and efficiently the system works under a given load |
