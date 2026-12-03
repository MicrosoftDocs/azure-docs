---
title: Production deployment examples
description: Describes some example deployments to help you understand how to scale your solution.
author: dominicbetts
ms.author: dobett
ms.topic: concept-article
ms.date: 11/24/2026
ms.service: azure-iot-operations

#CustomerIntent: I want to see some scaling recommendations before I before deploying to production.
---

# Production deployment examples

This article describes two example Azure IoT Operations deployments that collect data from edge and transfer it to the cloud. These examples are based on real-world scenarios that take hardware capability and data volumes into consideration. Use these examples to better understand how much data Azure IoT Operations can handle with certain hardware.

Microsoft used similar configurations and data volumes to validate Azure IoT Operations and measure its performance.

The article also provides performance metrics and recommendations for the Azure IoT Operations MQTT broker that you can use to help optimize performance for your deployment.

## Single node cluster

This example shows the capabilities of Azure IoT Operations when it runs on a host with relatively low hardware specification. In this example, Azure IoT Operations is deployed to a single node cluster. Data generated from assets is first aggregated with a PLC, and then sent to the Azure IoT Operations connector for OPC UA.

### Configuration

Example hardware specifications:

- K3s on Azure VM (Standard_D4ds_v5  with Intel Xeon Platinum 8370C), 4 core (4 vCPU), 16-GB memory, 30-GB storage.

- AKS-EE on P3 Tiny Workstation (13th Generation Intel® Core™ i7-13700 vPro® Processor), 16 core (24 threads), 32-GB memory, 1-TB storage.

The following table shows the MQTT broker configuration for the single node example:

| Parameter                | Value |
|--------------------------|-------|
| frontendReplicas         | 1     |
| frontendWorkers          | 2     |
| backendRedundancyFactor  | 2     |
| backendWorkers           | 1     |
| backendPartitions        | 1     |
| memoryProfile            | low   |

The end-to-end data flow in the example looks like this:

`Assets -> PLC -> Connector for OPC UA -> MQTT broker -> Data flows -> Event Hubs`

The data volumes in the example are:

- 125 assets aggregated by a single OPC UA server.
- 6,250 tags based on 50 tags for each asset. Each tag updates 2/second and has an average size of 20 bytes.
- The connector for OPC UA sends 125 message/second to the MQTT broker.
- One data flow pipeline pushes 6,250 tags to an Event Hubs endpoint.

In this example, Microsoft recommends using Event Hubs because you can only create one data flow instance with a 4-core CPU. If you choose Event Grid, it can only handle 100 messages/sec.

### Performance

Key performance metrics for this example include:

- Azure IoT Operations and its dependencies consume between 6 GB and 8-GB RAM.
- Azure IoT Operations and its dependencies consume on average 2,400-2,600 millicores.
- 100% of the data is pushed to Event Hubs.
- End-to-end data process latency is less than 10 seconds given ideal network conditions.

## Multi-node cluster

When Azure IoT Operations runs on a multi-node cluster, it can process more data and take advantage of the high-availability capabilities of Kubernetes. In this example, Azure IoT Operations is hosted on a 5-node cluster and processes approximately 50,000 data points per second from two different data sources.

### Configuration

Example hardware specifications:

- 5-node K3s with Azure VMs (Standard_D8d_v5 with Intel Xeon Platinum 8370C), 8 core (8 vCPU), 32-GB memory, 30 GB.

- 5-node K3S with P3 Tiny Workstations (13th Generation Intel® Core™ i7-13700 vPro® Processor), 16 core (24 threads), 32-GB memory, 1-TB storage.

The following table shows the MQTT broker configuration for the multi-node example:

| Parameter                | Value |
|--------------------------|-------|
| frontendReplicas         | 5     |
| frontendWorkers          | 4     |
| backendRedundancyFactor  | 2     |
| backendWorkers           | 4     |
| backendPartitions        | 5     |
| memoryProfile            | High  |

In this example, there are two types of data source. One connects through the connector for OPC UA, and one connects through the MQTT broker.

In this example, an asset doesn't represent a real piece of equipment, but is a logical grouping that aggregates data points and sends messages.

The first end-to-end data flow in the example looks like this:

`Assets -> PLC -> Connector for OPC UA -> MQTT broker -> Data flows -> Event Hubs`

The data volumes in the first data flow in the example are:

- 85 assets, aggregated by five OPC UA servers.
- 85,000 tags based on 1,000 tags for each asset. Each tag updates 1/second and has an average size of 8 bytes. Approximately 50% of the tag values change each cycle. The data point update rate is 45,000/second.
- The connector for OPC UA sends 85 message/second to the MQTT broker.
- One data flow pipeline pushes 85,000 tags to an Event Hubs endpoint.

The second end-to-end data flow in the example looks like this:

`MQTT client (Paho) -> MQTT Broker -> Data flows -> Event Hubs`

The data volumes in the second data flow in the example are:

- Two MQTT clients connected directly to MQTT broker.
- Each client publishes 10,000 values/second.
  - Approximately 1/3 of the tag values change each cycle.
  - Encoded with JSON format. Each item (value) with an approximate size of 180 bytes.

### Performance

Key performance metrics for this example include:

- Azure IoT Operations and its dependencies consume between 25 GB and 30 GB RAM.
- Azure IoT Operations and its dependencies consume on average 2,500-3,000 millicores.
- 100% of the data is pushed to Event Hubs.
- End-to-end data process latency is less than 10 seconds given ideal network conditions.

## MQTT broker metrics

When you deploy Azure IoT Operations in a production environment, it's crucial to understand the MQTT broker's performance characteristics. Whether you're handling IoT sensor data, real-time event streams, or enterprise messaging, knowing how the broker performs under load helps you optimize deployments.

This section provides the results of tests that were conducted using [emqtt-bench](https://github.com/emqx/emqtt-bench), an open-source MQTT v5.0 benchmark tool designed by EMQX, to evaluate the broker's performance under various conditions. All tests use MQTT QoS 1, which ensures **at least once** message delivery. QoS 1 strikes a balance between reliability and performance and produces results that more accurately represent real-world production scenarios where message loss is unacceptable, but the overhead of QoS 2 isn't justified.

The broker was tested under different conditions to observe how it handles increasing workloads:

- Varying publisher rates: Analyze throughput changes with increasing message rates.
- Different payload sizes: Measure the impact of small (16 B), medium (8 KB), and large (255 KB) payloads.
- Fan-in, balanced, and fan-out: Compare multiple publishers to one subscriber (fan-in) versus one publisher to many subscribers (fan-out) versus an equal number of publishers and subscribers (balanced).
- Publisher and subscriber configuration: Vary the number of publishers and subscribers across the three scenarios.

### Configuration

Test hardware specifications:

- Broker: 5-node K3s with Azure VMs (Standard_D4s_v5 Intel Xeon Platinum 8370C), 2 core (4 vCPU), 16-GB memory. Ubuntu Server 22.04 LTS.
- Client: 1-node Azure VM (Standard_D16s_v5 with Intel Xeon Platinum 8370C), 8 core (16 vCPUs), 64 GB memory for load testing. This more powerful 8-core VM was used to prevent the client from becoming a bottleneck, as EMQTT-bench by EMQX has high CPU consumption.

The following table shows the MQTT broker configuration used for these tests:

| Parameter                | Value  |
|--------------------------|--------|
| frontendReplicas         | 5      |
| frontendWorkers          | 4      |
| backendRedundancyFactor  | 2      |
| backendWorkers           | 4      |
| backendPartitions        | 5      |
| memoryProfile            | Medium |

A broker listener was configured with a load balancer on port 1883. The Azure IoT Operations configuration was optimized for performance testing and therefore TLS encryption, authentication, and diagnostics pods were disabled to reduce variability. In production, you should enable these features to ensure security and proper monitoring.

### Performance

The following table shows detailed performance metrics for the MQTT broker under fan-in, fan-out, and balanced scenarios.

| Scenario | Configuration | Payload Size | Max Throughput (msg/sec) | Data Throughput (MB/sec) | Average Latency (ms) | Workload Description |
| --- | --- | --- | --- | --- | --- | --- |
| Fan-In | 1000 pub 1 sub | 16 B | 41,352 | 0.63 | 124 | High-Load Fan-In |
|  | 1000 pub 1 sub | 8 KB | 14,439 | 112.67 | 26 | High-Load Fan-In |
|  | 1000 pub 1 sub | 255 KB | 992 | 246.8 | 520 | High-Load Fan-In |
| Balanced | 1 pub 1 sub | 16 B | 50,739 | 6.49 | 2 | Balanced Mixed-Load |
|  | 1 pub 1 sub | 8 KB | 9,500 | 77.8 | 10 | Balanced Mixed-Load |
|  | 1 pub 1 sub | 255 KB | 1,314 | 327.08 | 540 | Balanced Mixed-Load |
|  | 100 pub 100 sub | 16 B | 279,949 | 4.27 | 350 | Balanced Mixed-Load |
|  | 100 pub 100 sub | 8 KB | 34,193 | 266.95 | 139 | Balanced Mixed-Load |
|  | 100 pub 100 sub | 255 KB | 2,871 | 715.42 | 2,800 | Balanced Mixed-Load |
| Fan-Out | 1 pub 1000 sub | 16 B | 42,000 | 0.64 | 4 | Large-scale Broadcast Fan-Out |
|  | 1 pub 1000 sub | 8 KB | 15,003 | 117.25 | 6 | Large-scale Broadcast Fan-Out |
|  | 1 pub 1000 sub | 255 KB | 1,000 | 249.86 | 130 | Large-scale Broadcast Fan-Out |

Key observations from the performance tests include:

- Data throughput scales with payload size.

  Even though the number of messages per second drops with larger payloads, data throughput (MB/sec) increases significantly. For example:

  - Fan-In at 255 KB: 246.8 MB/sec
  - Balanced at 255 KB: 715.4 MB/sec

- Performs best in low-latency use cases.

  When message sizes are small (for example, 16 B, 8 KB) and the topology is lightweight (for example, 1 pub to 1 sub), the broker achieves:
  
  - Avg latency as low as 1-2 ms
  - Throughput over 270,000 msg/sec (Balanced scenario at 16 B)

  Ideal low-latency use cases:

  - Real-time control systems (for example, robotic arm commands, PLC feedback loops)
  - Smart home device synchronization
  - Autonomous vehicle telemetry coordination
  - Industrial automation events (for example, triggers from sensors to actuators)
  
  For time-sensitive operations, the broker provides sub-10 ms latencies and massive message fanout capability, even under constrained payload sizes.

- Fan-In saturates faster than fan-out.

  In QoS 1 tests, fan-in topologies (1000 devices → 1 endpoint) hit latency walls earlier than fan-out topologies (1 device → 1000 endpoints), even with similar message throughput.

  - Fan-In (8 KB): 14,439 msg/sec @ 26 ms latency
  - Fan-Out (8 KB): 15,003 msg/sec @ only 6 ms latency

  This result shows:

  - In fan-in, the broker handles thousands of simultaneous inbound QoS 1 acknowledgments — creating coordination pressure.
  - In fan-out, a single publisher sends at a controlled rate, making it easier for the broker to fan out efficiently.

### Optimization strategies

The Azure IoT Operations MQTT broker supports scalable, high-throughput, and low-latency messaging. To harness its full potential across diverse workload patterns, focus on balanced resource utilization and minimizing message delivery bottlenecks.

- Maximize throughput without overload

  Fan-out scenarios deliver strong throughput with consistently low latency, even with high subscriber counts. While they don't reach the raw message rate of balanced workloads, their efficiency under broadcast pressure makes them ideal for scenarios that require timely delivery to many endpoints.

  Recommended actions:

  - Batch and compress messages: Reduces overhead, which improves payload transmission rates.
  - Balance publish load: Distribute publishers evenly across broker nodes to avoid overloading a single point of ingestion.

- Maintain low latency for real-time use cases

  The broker excels in low-latency performance for small payloads and tightly coupled pub-sub pairs. For example, 1:1 scenarios with 16 B payloads achieve 2–6 ms latency. These characteristics are crucial for real-time, control-plane workloads.

  Recommended actions:

  - Use smaller payloads for time-sensitive operations: Critical for scenarios like robotics, actuator control, or telemetry alerting.
  - Load balance across nodes: Adjust broker cardinality, including frontend replicas (for client connection distribution) and backend partitions (for message throughput scaling) to ensure even load distribution across nodes and optimal performance.
  - Enable MQTT persistent sessions: Minimizes reconnection overhead for frequently offline clients.

- Optimize deployment scale for workload demands

  Scalability depends on configuring the right cardinality — the number of frontend replicas, backend partitions, and compute resources — to match your connection and throughput requirements.

  Recommended actions:

  - High connection load: Scale frontend replicas to match node count (for example, three replicas for three nodes) to distribute client connections evenly.
  - High message throughput: Increase backend partitions to parallelize message processing (for example, start with one partition per node and scale as needed).
  - Heavy payload scenarios: Allocate more memory and CPU to worker pods to avoid slowdowns from large payload serialization and transmission.
  - Backend resiliency: Ensure `redundancyFactor` remains at the default of 2 (or more) so that each partition has at least two replicas. This setting enables failover protection without extra configuration.
