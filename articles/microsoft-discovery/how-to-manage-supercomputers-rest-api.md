---
title: Manage Microsoft Discovery supercomputers by using REST APIs
description: Learn how to create and manage Microsoft Discovery supercomputers and node pools using the control-plane REST API.
author: anzaman
ms.author: alzam
ms.service: azure
ms.topic: how-to
ms.date: 12/07/2026
ms.custom: references_regions
---

# Manage Microsoft Discovery supercomputers by using REST APIs

This article explains how to prepare Microsoft Discovery Supercomputer infrastructure by using the control-plane REST API. You create a supercomputer, add node pools, monitor provisioning, scale compute, and clean up resources. To submit and monitor tool runs after provisioning, see [Submit and monitor jobs using REST APIs](how-to-run-jobs-supercomputer-rest-api.md).

Azure Discovery Supercomputers provide dedicated, cloud-hosted high-performance computing (HPC) infrastructure for running workloads such as AI model training, scientific simulations, and large-scale data processing. Node pools are the compute building blocks that run your tasks — each pool defines the VM size, scaling limits, and priority of the underlying virtual machine scale set.

## Prerequisites

Before you begin, make sure you have the following:

- An Azure subscription. If you don't have one, [create a free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- A resource group in a [supported region](#supported-regions).
- Azure CLI installed, or another tool to make authenticated REST calls (such as `curl` or Postman).
- The following **user-assigned managed identities** created in your subscription:
  - **Cluster identity** — used by the Supercomputer control plane.
  - **Kubelet identity** — used at the node level to pull container images. For a pre-created kubelet identity outside the AKS node resource group, AKS requires the cluster control-plane identity to have **Managed Identity Operator** scoped to the kubelet identity, not the reverse. This role permits identity assignment, not inheritance of the cluster identity's resource permissions. See [Pre-created kubelet managed identity](/azure/aks/managed-identity-overview#pre-created-kubelet-managed-identity) and [Discovery identity setup](concept-managed-identities.md#identity-slots-per-resource-type).
- A **virtual network** with:
  - A **system subnet** for the Supercomputer's managed system node pool.
  - A separate **management subnet** delegated to `Microsoft.ContainerService/managedClusters` for the AKS API server. This subnet is optional for `LoadBalancer` egress and required for user-defined routing or a private supercomputer.
  - One or more **node pool subnets** for your compute node pools (these must have connectivity to the system subnet).
- Sufficient **GPU quota** in your subscription for the VM sizes you plan to use (for example, `Standard_NC24ads_A100_v4` requires NCads A100 v4-series quota).

### Supported regions

Create the supercomputer resource in one of the following Discovery home regions:

[!INCLUDE [Supported home regions](includes/supported-home-regions.md)]

Region support doesn't guarantee model or compute capacity.

### API version

All examples in this article use API version `2026-06-01`.

### Authentication

All requests require a Microsoft Entra ID bearer token with the `user_impersonation` scope. To acquire a token using Azure CLI:

```bash
az account get-access-token --resource https://management.azure.com
```

Include the token in the `Authorization` header of every request:

```http
Authorization: Bearer <access-token>
```

---

## Step 1: Create a Supercomputer

A Supercomputer is the top-level resource that provides the managed AKS-backed cluster. You must create it before you can add node pools for your tasks.

### Request

```http
PUT https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}?api-version=2026-06-01
Content-Type: application/json
Authorization: Bearer <access-token>
```

### Request body

This example uses `LoadBalancer`, the service default for outbound traffic. It supplies a management subnet, but the management endpoint still has a public IP. If your policy prohibits that IP, configure a [private supercomputer](how-to-configure-supercomputer-network-security.md#private-supercomputer), including its network prerequisites and creation-time tag, before sending the request.

```json
{
  "location": "eastus",
  "tags": {
    "environment": "production",
    "project": "molecular-simulation"
  },
  "properties": {
    "subnetId": "/subscriptions/{subscriptionId}/resourceGroups/{networkRG}/providers/Microsoft.Network/virtualNetworks/{vnetName}/subnets/{systemSubnet}",
    "managementSubnetId": "/subscriptions/{subscriptionId}/resourceGroups/{networkRG}/providers/Microsoft.Network/virtualNetworks/{vnetName}/subnets/{mgmtSubnet}",
    "outboundType": "LoadBalancer",
    "systemSku": "Standard_D4s_v6",
    "identities": {
      "clusterIdentity": {
        "id": "/subscriptions/{subscriptionId}/resourceGroups/{identityRG}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/{clusterIdentityName}"
      },
      "kubeletIdentity": {
        "id": "/subscriptions/{subscriptionId}/resourceGroups/{identityRG}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/{kubeletIdentityName}"
      }
    }
  }
}
```

### Key properties

| Property | Required | Description |
|----------|----------|-------------|
| `location` | Yes | The Azure region for the Supercomputer. |
| `properties.subnetId` | Yes | System subnet for the managed node pool. |
| `properties.managementSubnetId` | No | Subnet for the AKS API server, delegated to `Microsoft.ContainerService/managedClusters`. |
| `properties.outboundType` | No | Network egress: `LoadBalancer` (default) or `None`. |
| `properties.systemSku` | No | VM SKU for system nodes: `Standard_D4s_v6` (default), `Standard_D4s_v5`, or `Standard_D4s_v4`. |
| `properties.identities.clusterIdentity.id` | Yes | ARM resource ID of the cluster managed identity. |
| `properties.identities.kubeletIdentity.id` | Yes | ARM resource ID of the kubelet managed identity. |

### Response

- **201 Created** — The Supercomputer is being provisioned. The response includes `Azure-AsyncOperation` and `Retry-After` headers.
- **200 OK** — The Supercomputer already exists and was updated.

### Azure CLI equivalent

```bash
az rest --method PUT \
  --url "https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}?api-version=2026-06-01" \
  --body @supercomputer-create.json
```

---

## Step 2: Wait for Supercomputer provisioning

Supercomputer creation is a long-running operation. Poll the resource until `provisioningState` reaches a terminal state.

```bash
while true; do
  STATE=$(az rest --method GET \
    --url "https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}?api-version=2026-06-01" \
    --query "properties.provisioningState" -o tsv) || exit 1
  echo "Provisioning state: ${STATE}"
  case "${STATE}" in
    Succeeded) break ;;
    Failed|Canceled) echo "Supercomputer provisioning did not succeed." >&2; exit 1 ;;
  esac
  sleep 30
done
```

| Provisioning state | Meaning |
|--------------------|---------|
| `Accepted` | The request has been accepted. |
| `Provisioning` | Infrastructure is being created. |
| `Succeeded` | The Supercomputer is ready. |
| `Failed` | Provisioning failed — check error details. |
| `Canceled` | The operation was canceled. |

> [!IMPORTANT]
> Do not create node pools until the Supercomputer reaches the `Succeeded` state.

---

## Step 3: Create a node pool for your tasks

Node pools define the compute capacity for running your tasks. Each node pool specifies the VM size (including GPU options), scaling limits, and priority.

### Request

```http
PUT https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}?api-version=2026-06-01
Content-Type: application/json
Authorization: Bearer <access-token>
```

### URI parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `subscriptionId` | string (UUID) | The ID of the target subscription. |
| `resourceGroupName` | string | The name of the resource group (1–90 characters, case-insensitive). |
| `supercomputerName` | string | Name of the parent Supercomputer. Must match `^[a-zA-Z0-9-]{3,24}$`. |
| `nodePoolName` | string | Name of the node pool. Must match `^[a-zA-Z0-9-]{3,24}$`. |

### Request body

```json
{
  "location": "eastus",
  "tags": {
    "workload": "ai-training",
    "gpu": "A100"
  },
  "properties": {
    "subnetId": "/subscriptions/{subscriptionId}/resourceGroups/{networkRG}/providers/Microsoft.Network/virtualNetworks/{vnetName}/subnets/{nodePoolSubnet}",
    "vmSize": "Standard_NC24ads_A100_v4",
    "minNodeCount": 0,
    "maxNodeCount": 4,
    "scaleSetPriority": "Regular"
  }
}
```

### Node pool properties

| Property | Required | Default | Description |
|----------|----------|---------|-------------|
| `location` | Yes | — | Must match the Supercomputer's region. |
| `properties.vmSize` | Yes | — | The VM size for compute nodes. |
| `properties.maxNodeCount` | Yes | — | Maximum number of nodes the pool can scale to (minimum: 1). |
| `properties.minNodeCount` | No | `0` | Minimum number of nodes. Set to `0` for scale-to-zero behavior. |
| `properties.subnetId` | Yes | — | The subnet for this node pool. Must have connectivity to the system subnet. |
| `properties.scaleSetPriority` | No | `Regular` | `Regular` for on-demand VMs or `Spot` for cost-optimized, interruptible VMs. |

### Response

- **201 Created** — The node pool is being provisioned. Includes `Azure-AsyncOperation` and `Retry-After` headers.
- **200 OK** — The node pool already exists and was updated.

#### Example response (201 Created)

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}",
  "name": "{nodePoolName}",
  "type": "Microsoft.Discovery/supercomputers/nodePools",
  "location": "eastus",
  "tags": {
    "workload": "ai-training",
    "gpu": "A100"
  },
  "systemData": {
    "createdBy": "user@contoso.com",
    "createdByType": "User",
    "createdAt": "2026-05-01T10:00:00Z",
    "lastModifiedBy": "user@contoso.com",
    "lastModifiedByType": "User",
    "lastModifiedAt": "2026-05-01T10:00:00Z"
  },
  "properties": {
    "provisioningState": "Accepted",
    "subnetId": "/subscriptions/.../subnets/nodePoolSubnet",
    "vmSize": "Standard_NC24ads_A100_v4",
    "maxNodeCount": 4,
    "minNodeCount": 0,
    "scaleSetPriority": "Regular"
  }
}
```

### Azure CLI equivalent

```bash
az rest --method PUT \
  --url "https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}?api-version=2026-06-01" \
  --body @nodepool-create.json
```

---

## Step 4: Wait for node pool provisioning

Poll the node pool resource until it reaches a terminal state, the same way you polled the Supercomputer.

```bash
while true; do
  STATE=$(az rest --method GET \
    --url "https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}?api-version=2026-06-01" \
    --query "properties.provisioningState" -o tsv) || exit 1
  echo "Node pool state: ${STATE}"
  case "${STATE}" in
    Succeeded) break ;;
    Failed|Canceled) echo "Node pool provisioning did not succeed." >&2; exit 1 ;;
  esac
  sleep 30
done
```

When the node pool reaches `Succeeded`, it's ready to accept tasks.

---

## Step 5: Add workload identities (optional)

If your tasks need to access Azure resources (such as Storage accounts or Key Vaults), add workload identities to the Supercomputer. These identities are available to workloads running on the node pools as federated credentials.

### Request

```http
PATCH https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}?api-version=2026-06-01
Content-Type: application/json
Authorization: Bearer <access-token>
```

### Request body

```json
{
  "properties": {
    "identities": {
      "workloadIdentities": {
        "/subscriptions/{subscriptionId}/resourceGroups/{identityRG}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/{workloadIdentityName}": {}
      }
    }
  }
}
```

### Response

- **200 OK** — The update completed synchronously.
- **202 Accepted** — The update is in progress. Poll using the `Location` header.

After the update completes, the workload identity's `principalId` and `clientId` are populated in the response:

```json
{
  "properties": {
    "identities": {
      "workloadIdentities": {
        "/subscriptions/.../userAssignedIdentities/workloadIdentityName": {
          "principalId": "00000000-0000-0000-0000-000000000001",
          "clientId": "00000000-0000-0000-0000-000000000002"
        }
      }
    }
  }
}
```

---

## Step 6: Scale your node pool

You can update a node pool's scaling limits, such as increasing its maximum capacity or allowing it to scale to zero when idle. Use the job API to cancel a job. Changing node count limits isn't a cancellation request.

### Request

```http
PATCH https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}?api-version=2026-06-01
Content-Type: application/json
Authorization: Bearer <access-token>
```

### Scale up for a large task

```json
{
  "properties": {
    "maxNodeCount": 16
  }
}
```

### Scale to zero after tasks complete

```json
{
  "properties": {
    "minNodeCount": 0,
    "maxNodeCount": 4
  }
}
```

You must set `maxNodeCount` to at least `1`. A minimum of `0` permits scale-to-zero behavior when the pool is idle while preserving capacity to run future jobs.

### Azure CLI equivalent

```bash
az rest --method PATCH \
  --url "https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}?api-version=2026-06-01" \
  --body '{"properties": {"maxNodeCount": 16}}'
```

---

## Step 7: Monitor your resources

### Get Supercomputer status

```http
GET https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}?api-version=2026-06-01
Authorization: Bearer <access-token>
```

### List node pools on a Supercomputer

```http
GET https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools?api-version=2026-06-01
Authorization: Bearer <access-token>
```

### List all Supercomputers in a resource group

```http
GET https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers?api-version=2026-06-01
Authorization: Bearer <access-token>
```

### List all Supercomputers in a subscription

```http
GET https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.Discovery/supercomputers?api-version=2026-06-01
Authorization: Bearer <access-token>
```

> [!TIP]
> List responses are paginated. If the response includes a `nextLink` property, make a GET request to that URL to retrieve the next page. Continue until `nextLink` is `null`.

---

## Step 8: Clean up resources

When your tasks are finished, delete the node pools first and then the Supercomputer.

### Delete a node pool

```http
DELETE https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}/nodePools/{nodePoolName}?api-version=2026-06-01
Authorization: Bearer <access-token>
```

**Response:** `202 Accepted` (deletion in progress) or `204 No Content` (already deleted).

### Delete the Supercomputer

```http
DELETE https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Discovery/supercomputers/{supercomputerName}?api-version=2026-06-01
Authorization: Bearer <access-token>
```

**Response:** `202 Accepted` (deletion in progress) or `204 No Content` (already deleted).

> [!WARNING]
> Deleting a Supercomputer removes all associated managed resources, including node pools and the managed resource group. This action cannot be undone. Ensure no active tasks are running before deletion.

---

## End-to-end example

This script creates a Supercomputer and GPU node pool, verifies readiness, and cleans up the infrastructure. It doesn't submit a compute task.

### Set variables

```bash
SUBSCRIPTION_ID="00000000-0000-0000-0000-000000000000"
RESOURCE_GROUP="rg-discovery-prod"
SC_NAME="sc-ml-eastus"
NODEPOOL_NAME="gpu-a100"
API_VERSION="2026-06-01"
SC_URL="https://management.azure.com/subscriptions/${SUBSCRIPTION_ID}/resourceGroups/${RESOURCE_GROUP}/providers/Microsoft.Discovery/supercomputers/${SC_NAME}"
NP_URL="${SC_URL}/nodePools/${NODEPOOL_NAME}"
```

### Create the Supercomputer

```bash
az rest --method PUT \
  --url "${SC_URL}?api-version=${API_VERSION}" \
  --body '{
    "location": "eastus",
    "properties": {
      "subnetId": "/subscriptions/'"${SUBSCRIPTION_ID}"'/resourceGroups/rg-network/providers/Microsoft.Network/virtualNetworks/vnet-discovery/subnets/snet-system",
      "managementSubnetId": "/subscriptions/'"${SUBSCRIPTION_ID}"'/resourceGroups/rg-network/providers/Microsoft.Network/virtualNetworks/vnet-discovery/subnets/snet-management",
      "systemSku": "Standard_D4s_v6",
      "identities": {
        "clusterIdentity": {
          "id": "/subscriptions/'"${SUBSCRIPTION_ID}"'/resourceGroups/rg-identity/providers/Microsoft.ManagedIdentity/userAssignedIdentities/id-sc-cluster"
        },
        "kubeletIdentity": {
          "id": "/subscriptions/'"${SUBSCRIPTION_ID}"'/resourceGroups/rg-identity/providers/Microsoft.ManagedIdentity/userAssignedIdentities/id-sc-kubelet"
        }
      }
    },
    "tags": { "environment": "production" }
  }'
```

### Wait for Supercomputer to be ready

```bash
while true; do
  STATE=$(az rest --method GET --url "${SC_URL}?api-version=${API_VERSION}" \
    --query "properties.provisioningState" -o tsv) || exit 1
  echo "Supercomputer state: ${STATE}"
  case "${STATE}" in
    Succeeded) break ;;
    Failed|Canceled) echo "Supercomputer provisioning did not succeed." >&2; exit 1 ;;
  esac
  sleep 30
done
```

### Create a GPU node pool

```bash
az rest --method PUT \
  --url "${NP_URL}?api-version=${API_VERSION}" \
  --body '{
    "location": "eastus",
    "properties": {
      "subnetId": "/subscriptions/'"${SUBSCRIPTION_ID}"'/resourceGroups/rg-network/providers/Microsoft.Network/virtualNetworks/vnet-discovery/subnets/snet-gpu",
      "vmSize": "Standard_NC24ads_A100_v4",
      "minNodeCount": 0,
      "maxNodeCount": 4,
      "scaleSetPriority": "Regular"
    },
    "tags": { "workload": "ai-training" }
  }'
```

### Wait for node pool to be ready

```bash
while true; do
  STATE=$(az rest --method GET --url "${NP_URL}?api-version=${API_VERSION}" \
    --query "properties.provisioningState" -o tsv) || exit 1
  echo "Node pool state: ${STATE}"
  case "${STATE}" in
    Succeeded) break ;;
    Failed|Canceled) echo "Node pool provisioning did not succeed." >&2; exit 1 ;;
  esac
  sleep 30
done
```

### Verify your infrastructure

```bash
# Check Supercomputer details
az rest --method GET --url "${SC_URL}?api-version=${API_VERSION}" \
  --query "{name:name, state:properties.provisioningState, sku:properties.systemSku}"

# List node pools
az rest --method GET --url "${SC_URL}/nodePools?api-version=${API_VERSION}" \
  --query "value[].{name:name, vmSize:properties.vmSize, min:properties.minNodeCount, max:properties.maxNodeCount, state:properties.provisioningState}"
```

### Clean up when tasks are done

This Bash example also requires `curl`. Node pool deletion is asynchronous. Poll the node pool URL for up to 30 minutes, and delete the Supercomputer only after a GET returns HTTP 404. Any other unexpected HTTP status or request failure stops cleanup. If polling times out, inspect the deletion operation before retrying.

```bash
# Delete node pool first
az rest --method DELETE --url "${NP_URL}?api-version=${API_VERSION}" || exit 1

ARM_TOKEN=$(az account get-access-token --resource https://management.azure.com \
  --query accessToken -o tsv) || exit 1
DELETION_DEADLINE=$((SECONDS + 1800))
HTTP_STATUS=""
while (( SECONDS < DELETION_DEADLINE )); do
  HTTP_STATUS=$(curl --silent --show-error --connect-timeout 10 --max-time 60 \
    --output /dev/null --write-out "%{http_code}" \
    --header "Authorization: Bearer ${ARM_TOKEN}" \
    "${NP_URL}?api-version=${API_VERSION}") || exit 1
  case "${HTTP_STATUS}" in
    404) break ;;
    200) sleep 30 ;;
    *) echo "Node pool deletion check returned HTTP ${HTTP_STATUS}; stopping." >&2; exit 1 ;;
  esac
done
if [[ "${HTTP_STATUS}" != "404" ]]; then
  echo "Timed out waiting for node pool deletion; Supercomputer was not deleted." >&2
  exit 1
fi

# Delete the Supercomputer only after the node pool is gone
az rest --method DELETE --url "${SC_URL}?api-version=${API_VERSION}" || exit 1
```

---

## Error handling

All API operations return standard Azure Resource Manager error responses on failure:

```json
{
  "error": {
    "code": "ResourceNotFound",
    "message": "The Resource 'Microsoft.Discovery/supercomputers/my-sc' under resource group 'my-rg' was not found.",
    "target": "supercomputerName",
    "details": [],
    "additionalInfo": []
  }
}
```

### Common error codes

| HTTP status | Error code | Description |
|-------------|------------|-------------|
| 400 | `InvalidRequestContent` | The request body is malformed or missing required properties. |
| 404 | `ResourceNotFound` | The specified resource does not exist. |
| 409 | `Conflict` | The resource is in a state that conflicts with the request (for example, creating a node pool on a Supercomputer that is still provisioning). |
| 429 | `TooManyRequests` | Throttled. Retry after the interval in the `Retry-After` header. |

---

## Related content

- [Supercomputers REST API reference](/rest/api/discovery/supercomputers?view=rest-discovery-2026-06-01&preserve-view=true)
- [Node Pools REST API reference](/rest/api/discovery/node-pools?view=rest-discovery-2026-06-01&preserve-view=true)
