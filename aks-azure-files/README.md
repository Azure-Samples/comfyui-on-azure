# Multi-Replica ComfyUI on AKS with Azure Files SSD (NFS 4.1)

Deploy **ComfyUI** across multiple NVIDIA GPU nodes on **Azure Kubernetes Service (AKS)** backed by **Azure Files SSD Provisioned v2 (`PremiumV2_LRS`, NFS 4.1)**—giving creative studios and enterprise visual-AI platforms a private, VNet-isolated multi-replica architecture with:

- **One shared read-only model library (`comfyui-models`, `ROX`):** Populate Flux.1, SDXL, LoRAs, VAEs, and ControlNets once via a CPU Job and mount `/mnt/models` read-only across every GPU replica via `extra_model_paths.yaml`.
- **One shared read-write media & workflow gallery (`comfyui-media`, `RWX`):** Every replica sees `/upload/image` inputs, rendered `/view` PNG/MP4 outputs, and saved `/userdata` workflows immediately across AKS nodes.
- **Pod-local NVMe isolation for scratch and SQLite (`comfyui.db`):** Keeps `--temp-directory`, `--previews-directory`, and `--database-url` on local `emptyDir` so multi-replica pods avoid SQLite-on-NFS contention and noisy preview IOPS.

> **Why this blueprint complements single-VM demos (`Azure-Samples/comfyui-on-azure`):** Single-VM deployments work well for solo prototyping, but production teams need autoscaling GPU replicas, cross-node failover, zero-copy model sharing, and shared studio galleries inside their own Azure VNet.

---

## Verified 2× NVIDIA A10 GPU Benchmarks (AKS `v1.35.10`, `westus2`)

Measured on `2× Standard_NV36ads_A10_v5` (`NVIDIA A10-24Q`, 24 GB VRAM each, PyTorch `2.11.0+cu128`, upstream `Comfy-Org/ComfyUI`) running real `1024×1024` text-to-image and `img2img` renders with OS page caches explicitly dropped (`echo 3 > /proc/sys/vm/drop_caches`) before every cold test:

| Workload (`1024×1024` Render on NVIDIA A10) | Azure Files SSD ROX (`1,000 MiB/s`) | Azure Managed Disk `P10` (`128 GiB` RWO) | Per-Pod HF `hf_xet` Download (`150 MiB/s`) | Azure Files Advantage |
| --- | --- | --- | --- | --- |
| **Flux.1-schnell FP8 (`17.24 GB`, 4 steps)** — Cold | **`36.22 s`** (`+29.97 s` load) | `107.32 s` (`+101.07 s` load) | `136.42 s` (`109.6 s` DL + load) | **`3.0×` faster vs. `P10` (`-71.1 s` GPU idle!) · `3.8×` vs. `hf_xet`** |
| **SDXL 1.0 Base (`6.94 GB`, 20 steps)** — Cold | **`25.83 s`** (`+9.47 s` load) | `57.30 s` (`+40.94 s` load) | `60.13 s` (`42.8 s` DL + load) | **`2.2×` faster vs. `P10` (`4.3×` faster load!) · `2.3×` vs. `hf_xet`** |
| **SDXL 1.0 Base (`6.94 GB`)** — Warm OS Cache | **`17.33 s`** (`+0.97 s` reload!) | N/A on 2nd node | Re-downloads on fresh pod | **Sub-1-second reload from Linux NFS page cache** |
| **2-Node Concurrent Cold Flux (`34.48 GB` total)** | **`35.75 s` wall** (`34.9 s` & `35.4 s`) | **Not supported (RWO)** | `136+ s` × 2 duplicate copies | **100% linear 2-node scaling · zero contention** |
| **Cross-Node GPU Pod Hop (Ready HTTP 200)** | **`10.66–12.57 s`** | `65.21 s` (detach + re-attach) | `12.6 s` + model re-download | **`5.2×` faster failover & scale-out** |
| **Cross-Node RWX Media (`/upload` → GPU `img2img` → `/view`)** | **`40 ms` cross-node `/view`** | **Not supported (RWO)** | Lost on pod restart | **Exact SHA-256 parity + 100% survival on pod kill** |

---

## Quick Start

### Prerequisites
- Azure CLI (`az`), `kubectl`, and an AKS cluster with an attached Azure Container Registry (ACR).
- GPU quota for `Standard_NV36ads_A10_v5` (24 GB A10, runs full `Flux.1-schnell FP8` + `SDXL 1.0`) or `Standard_NC4as_T4_v3` (16 GB T4, runs `SDXL 1.0`).

### 1. Build the ComfyUI GPU Image in ACR

```bash
az acr build --registry <acr-name> --image comfyui:cuda128 .
```

### 2. Add a Multi-Node GPU Pool to AKS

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

If your cluster does not already run the NVIDIA device plugin, deploy `nvcr.io/nvidia/k8s-device-plugin:v0.17.1` onto nodes labeled `workload=comfyui-gpu` and verify `kubectl get nodes -l workload=comfyui-gpu -o custom-columns="NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu"` reports `1` on each node.

### 3. Provision Azure Files SSD Shares & Populate Models Once

```bash
kubectl apply -f 01-storageclass-and-pvcs.yaml
kubectl apply -f 02-model-sync-job.yaml
kubectl wait --for=condition=complete job/comfyui-model-sync -n comfyui --timeout=600s
kubectl logs -n comfyui job/comfyui-model-sync
```

### 4. Deploy Multi-Replica ComfyUI Workers

Update `<acr-name>` in `04-comfyui-deployment.yaml`, then apply:

```bash
kubectl apply -f 03-extra-model-paths-configmap.yaml
kubectl apply -f 04-comfyui-deployment.yaml
kubectl rollout status deploy/comfyui-workers -n comfyui --timeout=300s
```

### 5. Verify Shared Model Discovery & API Access

```bash
kubectl port-forward -n comfyui svc/comfyui 8188:8188
curl -s http://127.0.0.1:8188/models/checkpoints
curl -s http://127.0.0.1:8188/models/loras
```

You should see `sd_xl_base_1.0.safetensors`, `flux1-schnell-fp8.safetensors`, and `sdxl_lightning_4step_lora.safetensors` served identically across both GPU replicas with zero local weight duplication.

---

## Production Guardrails

1. **Always write model updates atomically (`.tmp` → `mv`):** Never overwrite an active `.safetensors` file in place on a read-only shared NFS mount. ComfyUI supports `--disable-mmap` with zero measurable cold-load penalty (`36.16 s` vs. `36.22 s` on 17.24 GB Flux) if your environment needs extra protection against external file mutations.
2. **Keep SQLite & preview scratch off NFS:** Pass `--database-url sqlite:////tmp/comfyui-local/comfyui.db` (or external PostgreSQL), `--temp-directory /tmp/comfyui-local/temp`, and `--previews-directory /tmp/comfyui-local/previews`.
3. **Leave `--enable-assets` / `--enable-asset-hashing` off on shared worker fleets** (the default) so N pods do not concurrently `blake3`-hash hundreds of GiB of models at startup.
4. **Provisioned v2 `5×` throughput guardrail:** Use the CSI parameter `provisionedBandwidth` (not `provisionedBandwidthMiBps`) and size the share so your desired MiB/s sits within the Provisioned v2 `5×` guardrail (e.g., `1,000 GiB` for `1,000 MiB/s`).

---

## Cleanup

```bash
kubectl delete namespace comfyui
kubectl delete sc azurefiles-comfyui-models-v2 azurefiles-comfyui-media-v2
az aks nodepool delete -g <resource-group> --cluster-name <aks-cluster-name> --name gpupool
```
