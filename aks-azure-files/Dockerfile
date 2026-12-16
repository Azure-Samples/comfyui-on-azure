# Multi-replica ComfyUI GPU image for Azure Kubernetes Service (AKS)
# Build in Azure Container Registry:
#   az acr build --registry <acr-name> --image comfyui:cuda128 .
FROM nvidia/cuda:12.8.0-runtime-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

RUN apt-get update && apt-get install -y --no-install-recommends \
      python3.12 python3.12-venv python3-pip git curl libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/* \
    && ln -sf /usr/bin/python3.12 /usr/local/bin/python

WORKDIR /opt/ComfyUI

RUN git clone --depth 1 https://github.com/Comfy-Org/ComfyUI.git /opt/ComfyUI

RUN python -m pip install --break-system-packages \
      torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128 \
    && python -m pip install --break-system-packages -r requirements.txt

EXPOSE 8188

ENTRYPOINT ["python", "main.py"]
CMD ["--listen", "0.0.0.0", "--port", "8188", "--disable-auto-launch"]
