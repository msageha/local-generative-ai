# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
# NVIDIA GPU で動かす ComfyUI。Apple Silicon の構成ではホストで動かす (apps/shared/comfyui/serve.sh) ので使わない
FROM python:3.15.2-slim-trixie@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

# 版は apps/shared/comfyui/compose.yaml の build args で決め、ホストで動かすときと揃える
ARG COMFYUI_VERSION
ADD https://github.com/Comfy-Org/ComfyUI.git#${COMFYUI_VERSION} /opt/comfyui
WORKDIR /opt/comfyui
# NVIDIA 20 系以降の GPU は CUDA 13.0 以上の PyTorch が要る (ComfyUI の README)。PyPI の Linux 向けの torch は 2.11 から
# CUDA 13 で build されている。ComfyUI の README が案内する PyTorch の index は upload-time を返さず、--uploaded-prior-to で
# 公開から 7 日経った版に絞れないので、PyPI から入れる
RUN pip install --no-cache-dir --uploaded-prior-to P7D "torch>=2.11" torchvision torchaudio -r requirements.txt

EXPOSE 8188
# ComfyUI は base directory の下の custom_nodes を作らずに読み、無いと起動に失敗する (v0.46.0 で確認) ので先に作る。
# 既定では 127.0.0.1 だけで待ち受けるので、コンテナの外から届くよう全アドレスで待ち受ける
ENTRYPOINT ["sh", "-c", "mkdir -p /data/custom_nodes && exec python main.py --listen 0.0.0.0 --port 8188 --disable-auto-launch --base-directory /data"]
