---
title: How to accelerate LLM cold starts by using Azure Files as shared model storage for vLLM on AKS
description: Learn how to use Azure Files to share model weights across vLLM replicas on Azure Kubernetes Service (AKS) and avoid repeated downloads during cold starts.
author: sindamnataraj
ms.author: nasindam
ms.service: azure-file-storage
ms.topic: tutorial
ms.date: 12/16/2026
ms.custom: aks, vllm, ai-model-serving, llm-cold-start, shared-model-storage, provisioned-v2
---

# How to accelerate LLM cold starts by using Azure Files as shared model storage for vLLM on AKS

**Applies to:** ✔️ NFS file shares

Downloading large language model (LLM) weights separately for every GPU replica increases startup latency and network traffic. It can also leave GPUs idle while you pay for them. Azure Files SSD (NFS 4.1) provides shared, persistent storage so vLLM replicas can reuse model weights across GPU nodes.

This tutorial shows you how to configure Azure Files as shared model storage for vLLM on Azure Kubernetes Service (AKS), step by step.

Once the publisher job populates the share, new replicas can load existing weights instead of downloading them from Hugging Face Hub at startup. Each replica still needs to load the weights into GPU memory and initialize vLLM.

## Why use Azure Files as shared storage for AI model loading?

* **Download the weights once.** A job on a CPU node downloads the model before you start the GPU replicas. New replicas read the files directly from the share.
* **Reduce local disk usage.** Four pods that each copy a 62 GiB model need 248 GiB of local storage for the weights. A shared volume avoids those copies.

> [!NOTE]
> You can also use Azure Files as shared model storage with SGLang, KServe, KubeAI, and Hugging Face Text Generation Inference. The configuration varies by platform.

In this tutorial, you learn how to:

> [!div class="checklist"]
> * Create a storage class and a `ReadWriteMany` persistent volume claim (PVC).
> * Download the model weights to Azure Files from a CPU node.
> * Deploy vLLM replicas with read-only shared model weights.
> * Verify NFS prefetching and send an inference request.

## Architecture overview

```mermaid
flowchart LR
    HF[Hugging Face Hub / Model Registry] -->|Download once| JOB[CPU Publisher K8s Job]
    JOB -->|RW /models| AF[(Azure Files SSD Provisioned v2<br/>NFS 4.1 · RWX PVC)]
    AF -->|RO /models| P1[vLLM GPU Pod 1]
    AF -->|RO /models| P2[vLLM GPU Pod 2]
    AF -->|RO /models| PN[vLLM GPU Pod N]
```

This architecture separates model ingestion from GPU serving:

1. **Azure Files:** The Azure Files Container Storage Interface (CSI) driver provisions an NFS 4.1 share when you create the PVC.
2. **Publisher job:** A Kubernetes `Job` mounts the share with write access and downloads the model weights.
3. **GPU replicas:** Each vLLM pod mounts `/models` as read-only and loads the shared weights into its own GPU memory.

## Prerequisites

* An Azure subscription with enough GPU quota for four replicas. The test used four `Standard_NC24ads_A100_v4` nodes, each with one NVIDIA A100 80 GB GPU.
* An AKS cluster with:
  * A CPU node pool for cluster services and the publisher job.
  * A GPU user node pool with the NVIDIA device plugin installed.
  * The Azure Files CSI driver `file.csi.azure.com` version 1.35.0 or later for SSD provisioned v2.
* `kubectl` configured to connect to your AKS cluster.

## Plan storage capacity and throughput

The model needs about 62 GiB of space. The example provisions 10 TiB to support 5,120 MiB/s of throughput while four replicas load the model at the same time.

With Azure Files SSD provisioned v2, you set throughput and IOPS separately. Each is limited to [five times the recommended value](../../understanding-billing.md) for the share size, up to 10,340 MiB/s and 102,400 IOPS per share.

| Share size | Maximum throughput | Example `provisionedBandwidth` |
|---|---:|---:|
| 4 TiB | 2,550 MiB/s | `"2048"` |
| 10 TiB | 5,620 MiB/s | `"5120"` |

If you use provisioned v1 (`Premium_LRS`), performance scales with capacity. A 10 TiB share provides 1,125 MiB/s and 13,240 IOPS.

> [!TIP]
> Check the network bandwidth of your GPU nodes before choosing a throughput target. You pay for provisioned storage and performance even when the pods are idle. A 24-hour cooldown applies to decreases after an increase.

## Step 1: Create the storage class and shared claim

Save the following manifest as `azurefiles-vllm-storage.yaml`. It uses eight NFS connections and 1 MiB read and write buffers.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azurefiles-ai-nfs-v2
provisioner: file.csi.azure.com
parameters:
  skuName: PremiumV2_LRS
  protocol: nfs
  provisionedBandwidth: "5120"   # 5 GiB/s independent read throughput
  provisionedIops: "20000"
reclaimPolicy: Retain
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nconnect=8
  - noatime
  - rsize=1048576
  - wsize=1048576
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: vllm-model-store
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: azurefiles-ai-nfs-v2
  resources:
    requests:
      storage: 10Ti
```

Apply the manifest and wait for the PVC to bind:

```bash
kubectl apply -f azurefiles-vllm-storage.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/vllm-model-store --timeout=120s
```

> [!NOTE]
> The CSI driver provisions the NFS share and configures access from the AKS subnet through a `Microsoft.Storage` service endpoint. Verify that the cluster identity has permission to configure the subnet.

## Step 2: Download the model weights on a CPU node

Save the following job as `download-model-job.yaml`. It downloads `Qwen/Qwen2.5-32B-Instruct` into `/models`. The job doesn't request a GPU. If your cluster allows CPU workloads on GPU nodes, add a node selector for your CPU pool.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: download-qwen25-32b
  namespace: default
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hf-downloader
          image: python:3.11-slim
          command: ["/bin/sh", "-c"]
          args:
            - |
              set -e
              pip install -q huggingface_hub
              python -c "from huggingface_hub import snapshot_download; snapshot_download('Qwen/Qwen2.5-32B-Instruct', local_dir='/models/Qwen2.5-32B-Instruct', max_workers=16)"
              du -sh /models/Qwen2.5-32B-Instruct
          volumeMounts:
            - name: model-store
              mountPath: /models
          resources:
            requests:
              cpu: "4"
              memory: "8Gi"
      volumes:
        - name: model-store
          persistentVolumeClaim:
            claimName: vllm-model-store
```

Run the job and wait for completion:

```bash
kubectl apply -f download-model-job.yaml
kubectl wait --for=condition=complete job/download-qwen25-32b --timeout=600s
```

> [!TIP]
> For gated models, provide `HF_TOKEN` to the publisher job through a Kubernetes `Secret`. The inference pods don't need the token to read the downloaded weights.

## Step 3: Deploy vLLM replicas with shared model weights

Create a file named `vllm-deployment.yaml` that mounts `vllm-model-store` read-only at `/models`. Each replica reads the same model files without staging a full local copy.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-qwen25-32b
  namespace: default
spec:
  replicas: 4
  selector:
    matchLabels:
      app: vllm-qwen25-32b
  template:
    metadata:
      labels:
        app: vllm-qwen25-32b
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: vllm-qwen25-32b
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          args:
            - "/models/Qwen2.5-32B-Instruct"
            - "--served-model-name"
            - "Qwen/Qwen2.5-32B-Instruct"
            - "--dtype"
            - "bfloat16"
            - "--max-model-len"
            - "4096"
            - "--port"
            - "8000"
            # vLLM auto-detects NFS4 and enables multithreaded page-cache prefetching
            - "--safetensors-prefetch-num-threads"
            - "16"
          ports:
            - containerPort: 8000
              name: http
          resources:
            requests:
              cpu: "8"
              memory: "96Gi"
              nvidia.com/gpu: "1"
            limits:
              cpu: "20"
              memory: "180Gi"
              nvidia.com/gpu: "1"
          volumeMounts:
            - name: model-store-ro
              mountPath: /models
              readOnly: true
            - name: shm
              mountPath: /dev/shm
          startupProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 5
            failureThreshold: 180
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 5
      volumes:
        - name: model-store-ro
          persistentVolumeClaim:
            claimName: vllm-model-store
            readOnly: true
        - name: shm
          emptyDir:
            medium: Memory
            sizeLimit: "16Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: vllm-qwen25-32b
  namespace: default
spec:
  selector:
    app: vllm-qwen25-32b
  ports:
    - port: 80
      targetPort: 8000
```

> [!IMPORTANT]
> If your GPU nodes have taints, add matching `tolerations` under `spec.template.spec`. For example, Spot nodes can have the taint `kubernetes.azure.com/scalesetpriority=spot:NoSchedule`.

Deploy and monitor rollout:

```bash
kubectl apply -f vllm-deployment.yaml
kubectl rollout status deployment/vllm-qwen25-32b --timeout=600s
```

## Step 4: Verify NFS 4.1 prefetching and test inference

Check a pod's logs for `NFS4` detection and prefetching of model files into the operating system's page cache:

```bash
kubectl logs -l app=vllm-qwen25-32b --tail=50 | grep -E "NFS4|Prefetching|Loading weights|Model loading"
```

Expected output:

```output
INFO [weight_utils.py] Filesystem type for checkpoints: NFS4. Checkpoint size: 61.04 GiB. Available RAM: 180.00 GiB.
INFO [weight_utils.py] Prefetching checkpoint files into page cache started (in background, num_threads=16, block_size=16777216 bytes)
INFO [weight_utils.py] Prefetching checkpoint files into page cache finished in 41.42s
INFO [default_loader.py] Loading weights took 41.89 seconds
INFO [model_runner.py] Model loading took 61.18 GiB memory and 44.78 seconds
```

Send a test completion request to the in-cluster service:

```bash
kubectl run curl-test --rm -i --restart=Never --image=curlimages/curl:8.10.1 -- \
  curl -sS -X POST http://vllm-qwen25-32b/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen2.5-32B-Instruct","messages":[{"role":"user","content":"Summarize how Azure Files helps AI inference on AKS in one sentence."}],"max_tokens":60}'
```

## Clean up resources

Before you delete the claim, record its persistent volume name and the backing Azure file share. Delete the following Kubernetes resources when you finish testing:

```bash
kubectl delete deployment vllm-qwen25-32b
kubectl delete pvc vllm-model-store
kubectl delete storageclass azurefiles-ai-nfs-v2
```

> [!IMPORTANT]
> The storage class uses `Retain`. Deleting the PVC doesn't delete the persistent volume or the Azure file share. After you confirm that no workloads need the data, remove the released volume and delete the share to stop storage charges. Remove the test GPU nodes separately if you no longer need them.

## Related content

* [Use Azure Files for Azure Kubernetes Service (AKS) workloads](../../azure-kubernetes-service-workloads.md)
* [Understand Azure Files performance](../../understand-performance.md)
* [Retrieval-Augmented Generation (RAG) with Azure Files](../retrieval-augmented-generation/overview.md)
