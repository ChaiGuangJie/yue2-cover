# yue2-cover

Lightweight `linux/amd64` runtime Docker image (`ghcr.io/chaiguangjie/yue2-cover:latest`) for running **SheetSage2** + **YuE2-3B** inference on Vast.ai GPUs without pre-baking large model weights.

## What's Inside
- Base: `nvidia/cuda:12.4.1-runtime-ubuntu22.04`
- System tools: `ffmpeg`, `git`, `curl`, `uv`, `libsndfile1`, `libgomp1`, `openssh-server`
- Pre-cloned `/opt/YuE` repository and pre-built virtual environments (`torch==2.8.0+cu128`):
  - `/opt/YuE/.venv-sheetsage2` (Python 3.11)
  - `/opt/YuE/.venv-yue2` (Python 3.12)
- Model weights (`m-a-p/SheetSage2` and `m-a-p/YuE2-3B`) are **not** baked into the image and are fetched at runtime via `hf_transfer`.
