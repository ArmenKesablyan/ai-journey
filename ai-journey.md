So first things first I wanted to setup something a bit more complex than ollama.

Ollama is pretty basic and pretty much dockerized AI models. If I am to learn in depth about AI I must go deeper.

I swirled at the beginning but finally feel like I have caught on:

My System is a Nvidia RTX A2000 8GB on Ubuntu

So first things first I had to get my drivers setup properly...

```bash
sudo ubuntu-drivers devices
sudo ubuntu-drivers install
sudo reboot
```

verify everything is installed with 

```bash
nvidia-smi
```

well your also going to need python make sure you install the dev kind


Then you need 

```bash

wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb

sudo dpkg -i cuda-keyring_1.1-1_all.deb

sudo apt update && sudo apt install -y cuda-toolkit-12-8
```

make sure you have the python dev packages 


get into uv. Its made by a team called astral.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

# install venv with uv
uv venv
source .venv/bin/activate
```

now that you have created an Python environment go ahead and install vLLM. I followed the [vLLM Quickstart](https://docs.vllm.ai/en/stable/getting_started/quickstart/#prerequisites)


```bash
uv venv --python 3.12 --seed
source .venv/bin/activate
uv pip install vllm --torch-backend=auto
```
