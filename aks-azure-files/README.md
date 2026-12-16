# Multi-Replica ComfyUI on AKS with Azure Files SSD (NFS 4.1)

This guide shows how to run **ComfyUI** across multiple NVIDIA GPU nodes on **Azure Kubernetes Service (AKS)** using **Azure Files SSD Provisioned v2 (NFS 4.1)** as shared storage.

The root folder of this repository deploys ComfyUI on a single Azure VM, which is great for quick solo testing. When a creative studio or engineering team needs to serve multiple users or API traffic at scale, you usually run **several ComfyUI GPU pods at the same time** behind a load balancer. That immediately creates two storage problems:

1. **Huge model libraries get duplicated on every GPU:** Modern image and video models (such as Flux, SDXL, LoRAs, VAEs, and ControlNets) easily add up to 50 GB to 500+ GB. Downloading a full copy onto every new GPU pod wastes storage and keeps expensive GPUs sitting idle for minutes during scale-out.
2. **Uploads and generated images disappear across pods:** If a user uploads a reference image to Pod 1, runs a workflow on Pod 2, and tries to view the rendered image through Pod 3, pod-local disks fail because each pod can only see its own local files.

This blueprint solves both problems inside your own private Azure virtual network (VNet) by giving ComfyUI **two separate Azure Files shares** (one tuned for read-only model streaming, one for shared studio files) plus **local pod storage** for temporary scratch files.

---

## Architecture: How the Storage Tiers Work Together at Scale

A common mistake when moving ComfyUI to Kubernetes is putting models, user outputs, temporary previews, and ComfyUI's local SQLite database onto a single disk or a single shared folder. Those workloads behave very differently as you grow from 2 GPU pods to 10 or 50+ GPU pods.

Instead, this blueprint splits storage into **three clear tiers**:

```mermaid
flowchart TB
    subgraph Writers["Model Updates (CPU Only, Zero GPU Cost)"]
        Sync["Model Sync Job<br/>Downloads checkpoints once via hf_xet<br/>Writes .tmp file then renames atomically"]
    end

    subgraph Clients["Creators, Studios, and APIs"]
        LB["AKS Service / Load Balancer<br/>POST /upload/image, POST /prompt, GET /view"]
    end

    subgraph AKS["AKS GPU Fleet (Scales from 2 to N Replicas)"]
        direction LR
        subgraph Node1["GPU Node 1 (NVIDIA A10 / T4 / A100)"]
            Pod1["ComfyUI Pod 1<br/>/mnt/models (read-only)<br/>/mnt/media (read-write)<br/>/tmp/local (private NVMe)"]
            NVMe1[("Pod-Local Disk (emptyDir)<br/>temp previews<br/>local SQLite comfyui.db")]
            Pod1 <--> NVMe1
        end
        subgraph Node2["GPU Node 2 (NVIDIA A10 / T4 / A100)"]
            Pod2["ComfyUI Pod 2<br/>/mnt/models (read-only)<br/>/mnt/media (read-write)<br/>/tmp/local (private NVMe)"]
            NVMe2[("Pod-Local Disk (emptyDir)<br/>temp previews<br/>local SQLite comfyui.db")]
            Pod2 <--> NVMe2
        end
        subgraph NodeN["GPU Node N (Scale-Out Burst)"]
            PodN["ComfyUI Pod N<br/>/mnt/models (read-only)<br/>/mnt/media (read-write)<br/>/tmp/local (private NVMe)"]
            NVMeN[("Pod-Local Disk (emptyDir)<br/>temp previews<br/>local SQLite comfyui.db")]
            PodN <--> NVMeN
        end
    end

    subgraph Shares["Two Separate Azure Files SSD Provisioned v2 Shares (NFS 4.1)"]
        direction LR
        Models[("Share 1: comfyui-models (Read-Only on Workers)<br/>1,000+ GiB, High Bandwidth (1,000 to 5,000+ MiB/s)<br/>checkpoints, diffusion_models, loras, vae, clip<br/>Stored ONCE and shared across all GPU pods")]
        Media[("Share 2: comfyui-media (Read-Write Across All Pods)<br/>100+ GiB, Balanced IOPS and Low Latency<br/>input (uploads), output (PNG/MP4), user (workflows)<br/>Every pod sees new files right away")]
    end

    Sync -.->|"Write once (read-write)<br/>atomic .tmp -> rename"| Models
    LB --> Pod1
    LB --> Pod2
    LB --> PodN

    Models ==>|"Read-only (ROX)<br/>fast multi-GB model reads"| Pod1
    Models ==>|"Read-only (ROX)<br/>fast multi-GB model reads"| Pod2
    Models ==>|"Read-only (ROX)<br/>fast multi-GB model reads"| PodN

    Pod1 <-->|"Read-write (RWX)<br/>uploads & renders"| Media
    Pod2 <-->|"Read-write (RWX)<br/>cross-node img2img"| Media
    PodN <-->|"Read-write (RWX)<br/>shared gallery"| Media

    style Models fill:#dafbe1,stroke:#1a7f37,stroke-width:2px,color:#116329
    style Media fill:#ddf4ff,stroke:#0969da,stroke-width:2px,color:#0550ae
    style NVMe1 fill:#fff8c5,stroke:#bf8700,stroke-width:1.5px,color:#7c5200
    style NVMe2 fill:#fff8c5,stroke:#bf8700,stroke-width:1.5px,color:#7c5200
    style NVMeN fill:#fff8c5,stroke:#bf8700,stroke-width:1.5px,color:#7c5200
```

### Plain-English Guide to the Access Modes Used Here

If you are new to Kubernetes storage, three terms come up often:

- **ReadWriteOnce (RWO):** Standard cloud block disks (such as Azure Managed Disks) can only attach to **one node at a time**. You cannot share one block disk across multiple GPU nodes simultaneously, and moving a pod to another node requires detaching and re-attaching the disk.
- **ReadOnlyMany (ROX, or `readOnly: true` on a shared PVC):** **Many nodes can read the exact same files at the same time**, while worker pods are blocked from modifying or deleting them.
- **ReadWriteMany (RWX):** **Many nodes can read and write files in the same shared folder at the same time.**

### Why Each Tier Has Its Own Job at Scale

| Storage Tier | Access Mode & Backing | What Lives Here | How You Tune It at Scale | Why Keeping It Separate Matters (10 to 50+ GPU Pods) |
| --- | --- | --- | --- | --- |
| **Share 1: `comfyui-models`** | **Azure Files SSD v2 (NFS 4.1)**<br/>Mounted **read-only** on GPU workers; read-write only on the model sync Job | Large model weights: `checkpoints/`, `diffusion_models/`, `loras/`, `vae/`, `text_encoders/`, `controlnet/`, `upscale_models/` (wired via `extra_model_paths.yaml`) | **Scale Bandwidth** (`1,000` to `5,000+ MiB/s` as your GPU fleet grows) | **Zero weight duplication and fast scale-out.** A 200 GB model library is stored once instead of copied onto every GPU pod (which would waste 10 TB across 50 pods). Mounting read-only also guarantees no worker pod can accidentally overwrite or corrupt model weights. |
| **Share 2: `comfyui-media`** | **Azure Files SSD v2 (NFS 4.1)**<br/>Mounted **read-write (RWX)** across all GPU workers | `/mnt/media/input` (uploaded images and masks), `/mnt/media/output` (generated PNG and MP4 files), `/mnt/media/user` (shared saved workflows) | **Scale IOPS & Capacity** (`6,000+ IOPS`, `250+ MiB/s`) | **Stateless load balancing and studio durability.** Any pod can accept `/upload/image`, a pod on another node can render `img2img`, and a third pod can immediately serve `/view`. Keeping media on its own share prevents heavy model reads from slowing down user uploads and lets you apply separate backup policies. |
| **Tier 3: Pod-Local `/tmp`** | **Pod-local `emptyDir` (Node NVMe)**<br/>Private per pod, discarded when the pod stops | Temporary preview images (`--temp-directory`, `--previews-directory`) and ComfyUI's embedded SQLite file (`--database-url sqlite:////tmp/comfyui-local/comfyui.db`) | Uses fast local node disk (zero network traffic) | **No database lock errors or wasted IOPS.** ComfyUI creates many tiny preview files during generation and defaults its SQLite database (`comfyui.db`) inside `--user-directory`. Keeping both on local pod disk avoids SQLite-on-NFS file locking across multiple pods. |

---

## Live 2x NVIDIA A10 GPU Benchmark Results (AKS `westus2`)

We tested this exact blueprint on **AKS v1.35.10** with **2x `Standard_NV36ads_A10_v5`** nodes (`NVIDIA A10-24Q`, 24 GB VRAM each, PyTorch `2.11.0+cu128`, upstream `Comfy-Org/ComfyUI`) running real `1024x1024` image renders.

To keep every **cold** test honest and uncached, we explicitly flushed the Linux OS page cache (`echo 3 > /proc/sys/vm/drop_caches`) on the GPU nodes before each cold measurement.

| Test Scenario (`1024x1024` Render on NVIDIA A10) | Azure Files SSD ROX (`1,000 MiB/s`) | Azure Managed Disk `P10` (`128 GiB`, RWO) | Per-Pod Download (`hf_xet`, `150 MiB/s`) | Plain-English Takeaway |
| --- | --- | --- | --- | --- |
| **Cold Flux.1-schnell FP8 (`17.24 GB`, 4 steps)** | **36.22 s** (`+29.97 s` model load) | 107.32 s (`+101.07 s` model load) | 136.42 s (`109.6 s` download + load) | **3.0x faster than Managed Disk `P10`** (saves **71.1 seconds** of idle GPU billing per cold start) and **3.8x faster than per-pod download**. |
| **Cold SDXL 1.0 Base (`6.94 GB`, 20 steps)** | **25.83 s** (`+9.47 s` model load) | 57.30 s (`+40.94 s` model load) | 60.13 s (`42.8 s` download + load) | **2.2x faster end-to-end** (and **4.3x faster cold model load**) than Managed Disk `P10`. |
| **Warm OS Cache SDXL 1.0 (`6.94 GB`, after VRAM unload)** | **17.33 s** (`+0.97 s` reload) | Single node only | Must re-download on a fresh pod | Once a node has read a model from Azure Files, reloading it back into VRAM takes **under 1 second** from Linux RAM cache. |
| **2-Node Concurrent Cold Flux (`34.48 GB` read at once)** | **35.75 s wall** (`34.9 s` & `35.4 s`) | **Not possible (RWO = 1 node only)** | 136+ s each (2 duplicate copies) | **100% linear 2-node scaling.** Two GPU nodes cold-loaded 17.24 GB each at the exact same time with zero slowdown vs. 1 node (`36.22 s`). |
| **Cross-Node GPU Pod Move (Ready HTTP 200)** | **10.66 to 12.57 s** | 65.21 s (disk detach + re-attach) | 12.6 s + full model re-download | **5.2x faster failover and scale-out** because Azure Files requires no block-disk detach/attach handoff. |
| **Cross-Node Media (`/upload` -> GPU `img2img` -> `/view`)** | **40 ms `/view`** (exact SHA-256 match) | **Not possible (RWO)** | Lost when the pod terminates | Image uploaded to Node 1 was rendered on Node 2 (`4.42 s`) and read back on Node 1 in `40 ms`, surviving a forced pod kill with zero data loss. |

---

## Step-by-Step Quick Start

### Prerequisites

- Azure CLI (`az`) and `kubectl` connected to an AKS cluster with an attached Azure Container Registry (ACR).
- Quota for an NVIDIA GPU node pool:
  - **`Standard_NV36ads_A10_v5` (24 GB NVIDIA A10):** Recommended if you want to run large FP8 models such as **Flux.1-schnell (17.24 GB)** and **SDXL 1.0 (6.94 GB)** natively in VRAM.
  - **`Standard_NC4as_T4_v3` (16 GB NVIDIA T4):** Lower-cost option suitable for **SDXL 1.0** and LoRAs.

### Step 1. Build Your ComfyUI GPU Container Image in ACR

Comfy-Org does not publish an official Docker image, so this blueprint includes a clean `Dockerfile` built directly from upstream `Comfy-Org/ComfyUI` with PyTorch CUDA 12.8. Build and store it in your own private ACR:

```bash
az acr build --registry <acr-name> --image comfyui:cuda128 .
```

### Step 2. Add a 2-Node GPU Pool to Your AKS Cluster

This command adds two A10 GPU nodes, installs the NVIDIA GPU drivers, and applies a taint (`sku=gpu:NoSchedule`) so regular CPU workloads do not accidentally land on your expensive GPU nodes:

```bash
az aks nodepool add \
  --resource-group <resource-group> \
  --cluster-name <aks-cluster-name> \
  --name gpupool \
  --node-count 2 \
  --node-vm-size Standard_NV36ads_A10_v5 \
  --os-sku Ubuntu \
  --gpu-driver Install \
  --node-osdisk-size 128 \
  --node-taints sku=gpu:NoSchedule \
  --labels workload=comfyui-gpu
```

Confirm that Kubernetes sees `1` allocatable GPU on each node (if it shows `<none>`, deploy the standard NVIDIA Kubernetes device plugin `nvcr.io/nvidia/k8s-device-plugin:v0.17.1` onto nodes labeled `workload=comfyui-gpu`):

```bash
kubectl get nodes -l workload=comfyui-gpu -o custom-columns="NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu"
```

### Step 3. Create the Two Azure Files Shares and Download Models Once (CPU Job)

First, create the `comfyui` namespace, both Provisioned v2 NFS 4.1 StorageClasses, and the two shared PVCs (`comfyui-models` and `comfyui-media`).

Next, run `02-model-sync-job.yaml`. This runs on a **low-cost CPU node** (not a GPU node), downloads `SDXL 1.0`, `Comfy-Org/flux1-schnell-fp8`, and `SDXL-Lightning` LoRA once via Hugging Face's fast `hf_xet` client, and writes each file to a `.tmp` name before renaming it atomically into place:

```bash
kubectl apply -f 01-storageclass-and-pvcs.yaml
kubectl apply -f 02-model-sync-job.yaml
kubectl wait --for=condition=complete job/comfyui-model-sync -n comfyui --timeout=600s
kubectl logs -n comfyui job/comfyui-model-sync
```

### Step 4. Deploy Multi-Replica ComfyUI GPU Workers

Open `04-comfyui-deployment.yaml`, replace `<acr-name>` with your ACR name, and deploy the `extra_model_paths.yaml` ConfigMap plus two ComfyUI GPU replicas (spread across both GPU nodes):

```bash
kubectl apply -f 03-extra-model-paths-configmap.yaml
kubectl apply -f 04-comfyui-deployment.yaml
kubectl rollout status deploy/comfyui-workers -n comfyui --timeout=300s
```

### Step 5. Verify Shared Model Discovery

Port-forward the Kubernetes Service to your machine and query ComfyUI's model APIs:

```bash
kubectl port-forward -n comfyui svc/comfyui 8188:8188
curl -s http://127.0.0.1:8188/models/checkpoints
curl -s http://127.0.0.1:8188/models/loras
```

Both GPU replicas now serve `sd_xl_base_1.0.safetensors`, `flux1-schnell-fp8.safetensors`, and `sdxl_lightning_4step_lora.safetensors` from the single shared `comfyui-models` volume, and share all uploaded images, rendered outputs, and workflows through `comfyui-media`.

---

## Practical Production Tips (Learned from Live AKS Testing)

1. **Always update models atomically (write `.tmp`, then `mv`):** Never overwrite an active `.safetensors` file in place while GPU workers are reading from the shared volume. Writing to a temporary file and renaming it lets running ComfyUI pods discover new models immediately with zero restarts and zero stale NFS file handle errors.
2. **Optional `--disable-mmap` has zero speed penalty:** If your team prefers to disable memory-mapped model reads on network storage for extra safety, passing `--disable-mmap` delivered identical cold load times in our A10 testing (`36.16 s` vs. `36.22 s` on 17.24 GB Flux).
3. **Keep SQLite and preview scratch on pod-local disk:** By default, ComfyUI places `comfyui.db` inside `--user-directory`. Always set `--database-url sqlite:////tmp/comfyui-local/comfyui.db` (or point to an external PostgreSQL database) along with `--temp-directory` and `--previews-directory` on local `emptyDir`.
4. **Leave background asset hashing off on shared model pools:** Keep `--enable-assets` and `--enable-asset-hashing` disabled (their default) on multi-replica worker fleets so all pods do not try to `blake3`-hash hundreds of gigabytes of shared models at startup.
5. **Size Provisioned v2 shares for your target throughput:** In the AKS Azure Files CSI driver (`file.csi.azure.com`), the throughput parameter is `provisionedBandwidth` (in MiB/s). Azure Files Provisioned v2 enforces a 5x throughput limit relative to share size, so provisioning `1,000 MiB/s` requires at least a `1,000 GiB` share.

---

## Clean Up Resources

To stop all GPU and storage charges when you finish testing:

```bash
kubectl delete namespace comfyui
kubectl delete sc azurefiles-comfyui-models-v2 azurefiles-comfyui-media-v2
az aks nodepool delete -g <resource-group> --cluster-name <aks-cluster-name> --name gpupool
```