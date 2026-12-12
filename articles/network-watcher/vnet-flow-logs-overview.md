---
title: Virtual Network Flow Logs
titleSuffix: Azure Network Watcher
description: Learn about Azure Network Watcher virtual network flow logs and how to use them to record your virtual network's traffic. 
author: huzefafw
ms.author: srijanch
ms.service: azure-network-watcher
ms.topic: concept-article
ms.date: 02/10/2026
ms.custom: build-2025

# Customer intent: As an Azure administrator, I want to implement virtual network flow logs so that I can effectively monitor network traffic, optimize performance, and ensure compliance within my virtual network.
---

# Virtual network flow logs

Virtual network flow logs are a feature of Azure Network Watcher. You can use them to log information about IP traffic flowing through a virtual network.

Flow data from virtual network flow logs is sent to Azure Storage. From there, you can access the data and export it to any visualization tool, security information and event management (SIEM) solution, or intrusion detection system (IDS). Virtual network flow logs overcome some of the limitations of [Network security group flow logs](nsg-flow-logs-overview.md) and are more cost efficient.

## Why use flow logs?

It's vital to monitor, manage, and know your network so that you can protect and optimize it. You might need to know the current state of the network, who's connecting, and where users are connecting from. You might also need to know which ports are open to the internet, what network behavior is expected, what network behavior is irregular, and when sudden rises in traffic happen.

Flow logs are the source of truth for all network activity in your cloud environment. Whether you're in a startup that's trying to optimize resources or a large enterprise that's trying to detect intrusion, flow logs can help. You can use them for optimizing network flows, monitoring throughput, verifying compliance, detecting intrusions, and more.

## Common use cases

#### Network monitoring

- Identify unknown or undesired traffic.
- Monitor traffic levels and bandwidth consumption.
- Filter flow logs by IP and port to understand application behavior.
- Export flow logs to analytics and visualization tools of your choice to set up monitoring dashboards.

#### Usage monitoring and optimization

- Identify top talkers in your network.
- Combine with GeoIP data to identify cross-region traffic.
- Understand traffic growth for capacity forecasting.
- Use data to remove overly restrictive traffic rules.

#### Compliance

- Use flow data to verify network isolation and compliance with enterprise access rules.

#### Network forensics and security analysis

- Analyze network flows from compromised IPs and network interfaces.
- Export flow logs to any SIEM or IDS tool of your choice.

## Virtual network flow logs compared to network security group flow logs

Both virtual network flow logs and [network security group flow logs](nsg-flow-logs-overview.md) record IP traffic, but they differ in their behavior and capabilities.

Virtual network flow logs simplify the scope of traffic monitoring because you can enable logging at [virtual networks](../virtual-network/virtual-networks-overview.md). Traffic through all supported workloads within a virtual network is recorded.

Virtual network flow logs also avoid the need to enable multiple-level flow logging, such as in [network security group flow logs](nsg-flow-logs-overview.md#best-practices). In network security group flow logs, network security groups are configured at both the subnet and the network interface (NIC).

In addition to existing support to identify traffic that [network security group rules](../virtual-network/network-security-groups-overview.md) allow or deny, Virtual network flow logs support identification of traffic that [Azure Virtual Network Manager security admin rules](../virtual-network-manager/concept-security-admins.md) allow or deny. Virtual network flow logs also support evaluating the encryption status of your network traffic in scenarios where you're using [virtual network encryption](../virtual-network/virtual-network-encryption-overview.md?toc=/azure/network-watcher/toc.json).

> [!IMPORTANT]
> We recommend disabling network security group flow logs before enabling virtual network flow logs on the same underlying workloads to avoid duplicate traffic recording and additional costs.
> 
> If you enable network security group flow logs on the network security group of a subnet, then you enable virtual network flow logs on the same subnet or parent virtual network, you might get duplicate logging or only virtual network flow logs.

## How logging works

Key properties of virtual network flow logs include:

- Flow logs operate at Layer 4 of the Open Systems Interconnection (OSI) model and record all IP flows going through a virtual network.
- Logs are collected at one-minute intervals through the Azure platform. They don't affect your Azure resources or network traffic.
- Logs are written in the JavaScript Object Notation (JSON) format.
- Each log record contains the network interface that the flow applies to, 5-tuple information, traffic direction, flow state, encryption state, and throughput information.
- All traffic flows in your network are evaluated through the applicable [network security group rules](../virtual-network/network-security-groups-overview.md) or [Azure Virtual Network Manager security admin rules](../virtual-network-manager/concept-security-admins.md).
- Virtual Network flow logs operate at the virtual network level and therefore capture traffic for resources such as gateways by default. As a result, traffic passing through these gateways is included, which can lead to a higher volume of log data.

## Log format

Virtual network flow logs have the following properties:

- `time`: Time in UTC when the event was logged.
- `flowLogVersion`: Version of the flow log.
- `flowLogGUID`: Resource GUID of the `FlowLog` resource.
- `macAddress`: MAC address of the network interface where the event was captured.
- `category`: Category of the event. The category is always `FlowLogFlowEvent`.
- `flowLogResourceID`: Resource ID of the `FlowLog` resource.
- `targetResourceID`: Resource ID of the target resource that's associated with the `FlowLog` resource.
- `operationName`: Always `FlowLogFlowEvent`.
- `flowRecords`: Collection of flow records.
  - `flows`: Collection of flows. This property has multiple entries for access control lists (ACLs):
    - `aclID`: Identifier of the resource that's evaluating traffic, either a network security group or Virtual Network Manager. For traffic that's denied because of encryption, this value is `unspecified`.
    - `flowGroups`: Collection of flow records at a rule level:
    - `rule`: Name of the rule that allowed or denied the traffic. For traffic that's denied because of encryption, this value is `unspecified`.
    - `flowTuples`: String that contains multiple properties for the flow tuple in a comma-separated format:

    | Field | Description | Version 2 | Version 5 |
    | --- | --- | :---: | :---: |
    | Time stamp | Time stamp of when the flow occurred, in UNIX epoch format. | ✅ | ✅ |
    | Source IP | Source IP address. | ✅ | ✅ |
    | Destination IP | Destination IP address. | ✅ | ✅ |
    | Source port | Source port. | ✅ | ✅ |
    | Destination port | Destination port. | ✅ | ✅ |
    | Protocol | Layer 4 protocol of the flow, expressed in IANA assigned values. | ✅ | ✅ |
    | Flow direction | Direction of the traffic flow. Valid values are `I` for inbound and `O` for outbound. | ✅ | ✅ |
    | Flow state | State of the flow. Possible states are `B` (Begin), `C` (Continuing), `E` (End), and `D` (Deny). | ✅ | ✅ |
    | Flow encryption | Encryption state of the flow. The table after this list describes the possible values. | ✅ | ✅ |
    | Packets sent | Total number of packets sent from the source to the destination since the last update. | ✅ | ✅ |
    | Bytes sent | Total number of packet bytes sent from the source to the destination since the last update. Packet bytes include the packet header and payload. | ✅ | ✅ |
    | Packets received | Total number of packets sent from the destination to the source since the last update. | ✅ | ✅ |
    | Bytes received | Total number of packet bytes sent from the destination to the source since the last update. Packet bytes include the packet header and payload. | ✅ | ✅ |
    | PLS Link Identifier | Identifies the Private Endpoint-to-Private Link Service connection associated with the traffic flow. |  | ✅ |
    | Source NAT IP | Source IP address assigned by PLS SNAT for the traffic flow. |  | ✅ |
    | Source NAT Port | Source port assigned by PLS SNAT for the traffic flow. |  | ✅ |

> [!NOTE]
> Flow log version 5 must be supported in the region and subscription where you enable the feature. Currently, version 5 is supported in West Central US (WCUS), East Asia, and Canary regions. If the capability is in preview in your environment, validate the final public schema and regional availability before using it in production automation.

`Flow encryption` has the following possible encryption statuses:

| Encryption status | Description |
| ----------------- | ----------- |
| `X` | **Connection is encrypted**. Encryption is configured, and the platform encrypted the connection. |
| `NX` | **Connection is unencrypted**. This event is logged in two scenarios: <br> - When encryption isn't configured. <br> - When an encrypted virtual machine communicates with an endpoint that lacks encryption (such as an internet endpoint). |
| `NX_HW_NOT_SUPPORTED` | **Hardware is unsupported**. Encryption is configured, but the virtual machine is running on a host that doesn't support encryption. This problem usually happens because the field-programmable gate array (FPGA) isn't attached to the host or is faulty. Report this problem to Microsoft for investigation. |
| `NX_SW_NOT_READY` | **Software isn't ready**. Encryption is configured, but the software component (GFT) in the host networking stack isn't ready to process encrypted connections. This problem can happen when the virtual machine is starting for the first time, is restarting, or is redeployed. It can also happen when there's an update to the networking components on the host where virtual machine is running. In all these scenarios, the packet is dropped. The problem should be temporary. Encryption should start working after either the virtual machine is fully up and running or the software update on the host is complete. If the problem has a longer duration, report it to Microsoft for investigation. |
| `NX_NOT_ACCEPTED` | **Drop due to no encryption**. Encryption is configured on both source and destination endpoints, with a drop on unencrypted policies. If traffic encryption fails, the packet is dropped. |
| `NX_NOT_SUPPORTED` | **Discovery is unsupported**. Encryption is configured, but the encryption session wasn't established because the host networking stack doesn't support discovery. In this case, the packet is dropped. If you encounter this problem, report it to Microsoft for investigation. |
| `NX_LOCAL_DST` | **Destination is on the same host**. Encryption is configured, but the source and destination virtual machines are running on the same Azure host. In this case, the connection isn't encrypted by design. |
| `NX_FALLBACK` | **Fall back to no encryption**. Encryption is configured with the **Allow unencrypted** policy for both source and destination endpoints. The system attempted encryption but had a problem. In this case, the connection is allowed but isn't encrypted. For example, a virtual machine initially landed on a node that supports encryption, but this support was removed later. |

Traffic in your virtual networks is unencrypted (`NX`) by default. For encrypted traffic, see [Virtual network encryption](../virtual-network/virtual-network-encryption-overview.md?toc=/azure/network-watcher/toc.json).

## Sample log record

In the following example of virtual network flow logs, multiple records follow the property list described earlier.

> [!NOTE]
> Use the published version 5 field-order specification when you build parsers. Don't infer tuple positions from this abbreviated example. Treat the tuple as versioned data and branch parsing logic on flowLogVersion.

---

# [**Version 2**](#tab/version2)

```json
{
    "records": [
        {
            "time": "2022-09-14T09:00:52.5625085Z",
            "flowLogVersion": 4,
            "flowLogGUID": "66aa66aa-bb77-cc88-dd99-00ee00ee00ee",
            "macAddress": "112233445566",
            "category": "FlowLogFlowEvent",
            "flowLogResourceID": "/SUBSCRIPTIONS/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e/RESOURCEGROUPS/NETWORKWATCHERRG/PROVIDERS/MICROSOFT.NETWORK/NETWORKWATCHERS/NETWORKWATCHER_EASTUS2EUAP/FLOWLOGS/VNETFLOWLOG",
            "targetResourceID": "/subscriptions/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myVNet",
            "operationName": "FlowLogFlowEvent",
            "flowRecords": {
                "flows": [
                    {
                        "aclID": "00aa00aa-bb11-cc22-dd33-44ee44ee44ee",
                        "flowGroups": [
                            {
                                "rule": "DefaultRule_AllowInternetOutBound",
                                "flowTuples": [
                                    "1663146003599,10.0.0.6,192.0.2.180,23956,443,6,O,B,NX,0,0,0,0",
                                    "1663146003606,10.0.0.6,192.0.2.180,23956,443,6,O,E,NX,3,767,2,1580",
                                    "1663146003637,10.0.0.6,203.0.113.17,22730,443,6,O,B,NX,0,0,0,0",
                                    "1663146003640,10.0.0.6,203.0.113.17,22730,443,6,O,E,NX,3,705,4,4569",
                                    "1663146004251,10.0.0.6,203.0.113.17,22732,443,6,O,B,NX,0,0,0,0",
                                    "1663146004251,10.0.0.6,203.0.113.17,22732,443,6,O,E,NX,3,705,4,4569",
                                    "1663146004622,10.0.0.6,203.0.113.17,22734,443,6,O,B,NX,0,0,0,0",
                                    "1663146004622,10.0.0.6,203.0.113.17,22734,443,6,O,E,NX,2,134,1,108",
                                    "1663146017343,10.0.0.6,198.51.100.84,36776,443,6,O,B,NX,0,0,0,0",
                                    "1663146022793,10.0.0.6,198.51.100.84,36776,443,6,O,E,NX,22,2217,33,32466"
                                ]
                            }
                        ]
                    },
                    {
                        "aclID": "00aa00aa-bb11-cc22-dd33-44ee44ee44ee",
                        "flowGroups": [
                            {
                                "rule": "BlockHighRiskTCPPortsFromInternet",
                                "flowTuples": [
                                    "1663145998065,101.33.218.153,10.0.0.6,55188,22,6,I,D,NX,0,0,0,0",
                                    "1663146005503,192.241.200.164,10.0.0.6,35276,119,6,I,D,NX,0,0,0,0"
                                ]
                            },
                            {
                                "rule": "Internet",
                                "flowTuples": [
                                    "1663145989563,192.0.2.10,10.0.0.6,50557,44357,6,I,D,NX,0,0,0,0",
                                    "1663145989679,203.0.113.81,10.0.0.6,62797,35945,6,I,D,NX,0,0,0,0",
                                    "1663145989709,203.0.113.5,10.0.0.6,51961,65515,6,I,D,NX,0,0,0,0",
                                    "1663145990049,198.51.100.51,10.0.0.6,40497,40129,6,I,D,NX,0,0,0,0",
                                    "1663145990145,203.0.113.81,10.0.0.6,62797,30472,6,I,D,NX,0,0,0,0",
                                    "1663145990175,203.0.113.5,10.0.0.6,51961,28184,6,I,D,NX,0,0,0,0",
                                    "1663146015545,192.0.2.10,10.0.0.6,50557,31244,6,I,D,NX,0,0,0,0"
                                ]
                            }
                        ]
                    }
                ]
            }
        }
    ]
}

```

# [**Version 5**](#tab/version5)


```json
{
  "records": [
    {
      "time": "2022-09-14T09:00:52.5625085Z",
      "flowLogVersion": 5,
      "flowLogGUID": "66aa66aa-bb77-cc88-dd99-00ee00ee00ee",
      "macAddress": "112233445566",
      "category": "FlowLogFlowEvent",
      "flowLogResourceID": "/SUBSCRIPTIONS/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e/RESOURCEGROUPS/NETWORKWATCHERRG/PROVIDERS/MICROSOFT.NETWORK/NETWORKWATCHERS/NETWORKWATCHER_EASTUS2EUAP/FLOWLOGS/VNETFLOWLOG",
      "targetResourceID": "/subscriptions/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myVNet",
      "operationName": "FlowLogFlowEvent",
      "flowRecords": {
        "flows": [
          {
            "aclID": "00aa00aa-bb11-cc22-dd33-44ee44ee44ee",
            "flowGroups": [
              {
                "rule": "DefaultRule_AllowInternetOutBound",
                "flowTuples": [
                  "1663146003599,10.0.0.6,192.0.2.180,23956,443,6,O,B,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146003606,10.0.0.6,192.0.2.180,23956,443,6,O,E,NX,3,767,2,1580,822134362,10.26.252.5,4890",
                  "1663146003637,10.0.0.6,203.0.113.17,22730,443,6,O,B,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146003640,10.0.0.6,203.0.113.17,22730,443,6,O,E,NX,3,705,4,4569,822134362,10.26.252.5,4890",
                  "1663146004251,10.0.0.6,203.0.113.17,22732,443,6,O,B,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146004251,10.0.0.6,203.0.113.17,22732,443,6,O,E,NX,3,705,4,4569,822134362,10.26.252.5,4890",
                  "1663146004622,10.0.0.6,203.0.113.17,22734,443,6,O,B,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146004622,10.0.0.6,203.0.113.17,22734,443,6,O,E,NX,2,134,1,108,822134362,10.26.252.5,4890",
                  "1663146017343,10.0.0.6,198.51.100.84,36776,443,6,O,B,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146022793,10.0.0.6,198.51.100.84,36776,443,6,O,E,NX,22,2217,33,32466,822134362,10.26.252.5,4890"
                ]
              }
            ]
          },
          {
            "aclID": "00aa00aa-bb11-cc22-dd33-44ee44ee44ee",
            "flowGroups": [
              {
                "rule": "BlockHighRiskTCPPortsFromInternet",
                "flowTuples": [
                  "1663145998065,101.33.218.153,10.0.0.6,55188,22,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146005503,192.241.200.164,10.0.0.6,35276,119,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890"
                ]
              },
              {
                "rule": "Internet",
                "flowTuples": [
                  "1663145989563,192.0.2.10,10.0.0.6,50557,44357,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663145989679,203.0.113.81,10.0.0.6,62797,35945,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663145989709,203.0.113.5,10.0.0.6,51961,65515,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663145990049,198.51.100.51,10.0.0.6,40497,40129,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663145990145,203.0.113.81,10.0.0.6,62797,30472,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663145990175,203.0.113.5,10.0.0.6,51961,28184,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890",
                  "1663146015545,192.0.2.10,10.0.0.6,50557,31244,6,I,D,NX,0,0,0,0,822134362,10.26.252.5,4890"
                ]
              }
            ]
          }
        ]
      }
    }
  ]
}
```

---

## Log tuple and bandwidth calculation

---

# [**Version 2**](#tab/version2)

| Timestamp (Unix epoch) | Source IP address | Destination IP address | Source port | Destination port | Protocol number (IANA) | Traffic flow | Flow state | Flow encryption status | Packets from source to destination | Bytes from source to destination | Packets from destination to source | Bytes from destination to source |
|---|---|---|---:|---:|---:|---|---|---|---:|---:|---:|---:|
| 1708978215 | 203.0.113.105 | 10.0.0.5 | 35370 | 23 | 6 | I | B | NX |  |  |  |  |
| 1708978215 | 203.0.113.105 | 10.0.0.5 | 35370 | 23 | 6 | I | C | NX | 1021 | 588096 | 8005 | 4610880 |
| 1708978215 | 203.0.113.105 | 10.0.0.5 | 35370 | 23 | 6 | I | E | NX | 52 | 29952 | 47 | 27072 |

# [**Version 5**](#tab/version5)

| Timestamp (Unix epoch) | Source IP address | Destination IP address | Source port | Destination port | Protocol number (IANA) | Traffic flow | Flow state | Flow encryption status | Packets from source to destination | Bytes from source to destination | Packets from destination to source | Bytes from destination to source | Private Link Service link identifier | Source network address translation IP address | Source network address translation port |
|---|---|---|---:|---:|---:|---|---|---|---:|---:|---:|---:|---:|---|---:|
| 1708978215 | 10.10.1.4 | 192.168.2.4 | 35370 | 443 | 6 | I | B | NX |  |  |  |  | 536871234 | 192.168.1.100 | 6047 |
| 1708978215 | 10.10.1.4 | 192.168.2.4 | 35370 | 443 | 6 | I | C | NX | 1021 | 588096 | 8005 | 4610880 | 536871234 | 192.168.1.100 | 6047 |
| 1708978215 | 10.10.1.4 | 192.168.2.4 | 35370 | 443 | 6 | I | E | NX | 52 | 29952 | 47 | 27072 | 536871234 | 192.168.1.100 | 6047 |

---

Here's an example bandwidth calculation for flow tuples from a TCP conversation between `203.0.113.105:35370` and `10.0.0.5:23`:

`1708978215,203.0.113.105,10.0.0.5,35370,23,6,I,B,NX,,,,`
`1708978215,203.0.113.105,10.0.0.5,35370,23,6,I,C,NX,1021,588096,8005,4610880`
`1708978215,203.0.113.105,10.0.0.5,35370,23,6,I,E,NX,52,29952,47,27072`

For continuation (`C`) and end (`E`) flow states, byte and packet counts are aggregate counts from the time of the previous flow's tuple record. In the example conversation, the total number of packets transferred is 1,021 + 52 + 8,005 + 47 = 9,125. The total number of bytes transferred is 588,096 + 29,952 + 4,610,880 + 27,072 = 5,256,000.

## networkInterfaceIP in flow logs

The `networkInterfaceIP` field adds capture-side interface context to virtual network flow-log records. It records the IP address or addresses of the network interface on which a flow was captured. This information helps you identify the resource associated with the captured flow, attribute the record to the correct resource ID, and understand where the traffic was observed along its path.

Use this field to distinguish the network interface at the capture point, including interfaces that use IPv4 or dual-stack addressing. The field can also help you identify intermediate interfaces, including next-hop points, that traffic passes through when you correlate flow-log records across multiple resources.

The `networkInterfaceIP` value is recorded at the flow-log record level.

The following table describes common scenarios for using the field.

| Scenario | How the field helps |
|---|---|
| Resource attribution | Helps identify the resource associated with the captured flow and attribute the flow-log record to the correct resource ID. |
| Capture-point identification | Shows the network-interface address at the point where the flow was captured. |
| Next-hop tracing | Helps identify intermediate interfaces and next-hop points that traffic passes through when you correlate flow logs across resources. |
| Dual-stack visibility | Can include both IPv4 and IPv6 addresses when the captured network interface is configured for dual stack. |

### Field schema and examples

`networkInterfaceIP` is a record-level array of IP address strings. This field applies to the enclosing flow-log record and provides capture-interface context for that record. 

| Property | Description |
|---|---|
| JSON type | An array of IP address strings. The array can be empty. |
| Scope | Record level. The value identifies the network interface on which the flow was captured. |
| IPv4 interface | The array contains the IPv4 address associated with the capture-side network interface. |
| Dual-stack interface | The array can contain both the IPv4 and IPv6 addresses associated with the capture-side network interface. |
| Unidentified interface IP | The field contains an empty array (`[]`) when the interface IP address can't be identified. |

The following examples show the field placement and array format in a flow-log record.


---

# [**IPv4**](#tab/ipv4)

```json
{
  "time": "<timestamp>",
  "macAddress": "<mac-address>",
  "networkInterfaceIP": [
    "10.0.0.4"
  ],
  "category": "FlowLogFlowEvent",
  "flowLogVersion": 4,
  "flowRecords": {
    ...
  }
}
```

# [**Dual-stack**](#tab/dualstack)


```json
{
  "time": "<timestamp>",
  "macAddress": "<mac-address>",
  "networkInterfaceIP": [
    "10.0.0.4",
    "2001:db8::4"
  ],
  "category": "FlowLogFlowEvent",
  "flowLogVersion": 4,
  "flowRecords": {
    ...
  }
}
```

---

Use `FlowCapturedAtResourceIp` in Kusto Query Language (KQL) queries to retrieve flow records associated with a specific captured resource IP address and to perform further analysis on the resulting traffic.

> [!NOTE]
> The `networkInterfaceIP` value is always an array. The array can contain one IPv4 address, both IPv4 and IPv6 addresses for dual-stack interfaces, or no values when the interface IP address can't be identified.
> In ingestion schemas and downstream processing, retain the field name as `networkInterfaceIP` and preserve its value as an array. Ensure that downstream consumers support both IPv4 and IPv6 address strings.

## Platform Rules

#### What is a platform rule in flow logs

In flow logs, a platform rule represents network traffic that is processed by the Azure platform itself rather than by user‑configured rules, such as Network Security Groups (NSGs) or Azure Virtual Network Manager rules. This traffic is handled automatically by the platform and is not the result of an explicit allow or deny rule defined within a deployment. Platform rule entries provide visibility into system‑managed or infrastructure‑level traffic. If analysis is focused only on traffic evaluated by explicitly configured rules, these entries can be filtered out during log analysis.

In some scenarios, traffic associated with you application or workload may appear under a platform rule. This can occur in a limited number of well‑understood cases, such as when load‑balanced connections are recreated as part of normal platform operations, or when return traffic does not require rule evaluation for the response path. In these cases, the traffic is processed as expected, but the flow log may associate it with a platform rule instead of a user‑defined rule.

#### Does the presence of platform rules affect traffic?

No. Platform rules do not change your traffic behavior, connectivity, security posture, or performance. They only affect how certain network flows are represented in flow logs. Platform rule entries are provided for informational purposes. Excluding them from analysis does not impact how traffic is handled. If traffic appears under a platform rule and does not align with the scenarios described above, the behavior can be investigated further. In such cases, reaching out through Azure support channels is recommended so the flow logs can be reviewed in detail.

## Private Link Service support

Today, the source address that's visible at the backend is commonly the Private Link Service (PLS) source network address translation (SNAT) address. Although this translated address is required for dataplane delivery, it can make it difficult to identify the original client and Private Endpoint connection that initiated the flow. Flow log version 5 adds Network Address Translation (NAT) and Private Link context to virtual network flow logs so service providers can trace connections from the original client, through the Private Endpoint and PLS translation layer, to the backend workload. By using this addition, the record keeps the backend flow details and adds context that identifies the original source, the translated PLS address information, and the Private Link connection identifier used for correlation.

Use PLS flow log enrichment when you operate or support a service that is exposed through Private Link Service and need end-to-end source visibility. The enriched fields help distinguish the original client identity from the translated PLS identity, which is especially useful in environments with overlapping address spaces, multiple Private Endpoints, or shared backend infrastructure.
- Troubleshoot connectivity by following the path from client to Private Endpoint, PLS, and backend.
- Correlate backend traffic with the Private Endpoint connection that sent it.
- Retain both original and translated endpoint context for investigations and support cases.
- Improve downstream analytics by parsing versioned flow records that contain PLS-specific context.

> [!NOTE]
> Support for provisioning flow log version 5 by using Azure PowerShell was introduced in Az PowerShell version 16.4.0.

> [!IMPORTANT]
> Flow log version 5 Private Link context applies only to Private Link Service (PLS) traffic captured at the backend. Capturing traffic at private endpoint (PE) NICs isn't currently supported.

## Considerations for virtual network flow logs

### Storage account

- **Location**: The storage account must be in the same region as the virtual network.
- **Subscription**: The storage account must be in the same subscription of the virtual network or in a subscription associated with the same Microsoft Entra tenant of the virtual network's subscription.
- **Performance tier**: The storage account must be standard. Premium storage accounts aren't supported.
- **Self-managed key rotation**: If you change or rotate the customer-managed encryption keys to your storage account, virtual network flow logs stop working. To fix this problem, you must disable and then re-enable virtual network flow logs.
- **Retention policy rules:** Currently, a storage account supports 100 rules, and each rule can accommodate 10 blob prefixes. For more information, see [How many retention policy rules can a storage account have?](frequently-asked-questions.yml#how-many-retention-policy-rules-can-a-storage-account-have-)
- **Blob operations:** Virtual network flow logs are ingested into a block blob at one-minute intervals by appending blocks. While ingestion is in progress, don't perform operations that modify the blob's block structure, such as editing, overwriting, or deleting the blob content. These operations can cause all subsequent flow log write operations to fail for that specific hour's blob.

### ExpressRoute gateway traffic

Outbound flows from virtual machines (VMs) to ExpressRoute circuit aren't recorded if flow logging is enabled on the ExpressRoute gateway subnet. Such flows must be recorded at the subnet or NIC of the VM. Traffic also bypasses the ExpressRoute gateway when [FastPath](../expressroute/about-fastpath.md) is enabled and isn't recorded if flow logging is enabled on the ExpressRoute gateway subnet.

### Incompatible services

Currently, these Azure services don't support virtual network flow logs:

- [Azure Container Instances](/azure/container-instances/container-instances-overview?toc=/azure/network-watcher/toc.json)
- [Azure Container Apps](/azure/container-apps/overview?toc=/azure/network-watcher/toc.json)
- [Azure Logic Apps](../logic-apps/logic-apps-overview.md?toc=/azure/network-watcher/toc.json) 
- [Azure Functions](../azure-functions/functions-overview.md?toc=/azure/network-watcher/toc.json)
- [Azure DNS Private Resolver](../dns/dns-private-resolver-overview.md?toc=/azure/network-watcher/toc.json)
- [App Service](../app-service/overview.md?toc=/azure/network-watcher/toc.json)
- [Azure Database for MariaDB](/azure/mariadb/overview?toc=/azure/network-watcher/toc.json)
- [Azure Database for MySQL](/azure/mysql/single-server/overview?toc=/azure/network-watcher/toc.json)
- [Azure Database for PostgreSQL](/azure/postgresql/single-server/overview?toc=/azure/network-watcher/toc.json)
- [Azure SQL Managed Instance](/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview?toc=/azure/network-watcher/toc.json)
- [Azure NetApp Files](/azure/azure-netapp-files/azure-netapp-files-introduction?toc=/azure/network-watcher/toc.json)
- [Microsoft Power Platform](/power-platform?toc=/azure/network-watcher/toc.json)

> [!NOTE]
> App services deployed under an Azure App Service plan don't support virtual network flow logs. To learn more, see [How virtual network integration works](../app-service/overview-vnet-integration.md#how-regional-virtual-network-integration-works).

## Pricing

- Virtual network flow logs are charged per gigabyte of ***Network flow logs collected*** and come with a free tier of 5 GB/month per subscription.

- If traffic analytics is enabled with virtual network flow logs, traffic analytics pricing applies at per gigabyte processing rates. Traffic analytics isn't offered with a free tier of pricing. For more information, see [Network Watcher pricing](https://azure.microsoft.com/pricing/details/network-watcher/).

- Storage of logs is charged separately. For more information, see [Azure Blob Storage pricing](https://azure.microsoft.com/pricing/details/storage/blobs/).
  
- Virtual Network Flow Logs extend logging coverage beyond network security boundaries to include platform and application‑level traffic scenarios. This broader scope supports additional use cases and traffic patterns, which may result in higher log volumes compared to more narrowly scoped flow logging configurations.

## Supported scenarios

The following table outlines the support scope of flow logs.

| Scope | Network security group flow logs | Virtual network flow logs |
| --- | --- | --- |
| Bytes and packets in stateless flows | Not supported | Supported |
| Identification of virtual network encryption  | Not supported | Supported |
| Azure API management  | Not supported | Supported |
| Azure Application Gateway | Not supported | Supported |
| Azure Virtual Network Manager | Not supported | Supported |
| ExpressRoute gateway | Not supported | Supported |
| ExpressRoute FastPath | Not supported | Not supported |
| Virtual machine scale sets | Supported | Supported |
| VPN gateway | Not supported | Supported |

> [!NOTE]
> Azure API Management supports both VNet Injection and VNet Integration deployment models. Traffic Analytics currently supports only Azure API Management instances deployed using VNet Injection. VNet Integration deployments aren't supported.

## Availability

The following tables list the supported regions where you can enable virtual network flow logs.

[!INCLUDE [Traffic analytics availability](../../includes/network-watcher-flow-logs-availability.md)]

## Related content

- [Tutorial: Log network traffic to and from a virtual network using the Azure portal](vnet-flow-logs-tutorial.md)
- [Create, change, enable, disable, or delete virtual network flow logs](vnet-flow-logs-manage.md)
- [Traffic analytics overview](traffic-analytics.md)
