# 🚀 ProjectHack27: Scope2WBS - Azure Deployment Guide

Welcome to the official deployment documentation for **Scope2WBS** (Team 2A). This project integrates a local Artificial Intelligence engine (Qwen2.5) with an administration interface (Open WebUI) and a functional Microsoft Teams clone to automate the creation of Work Breakdown Structures (WBS).

## 🏗️ System Architecture

Our infrastructure follows a hybrid reverse-proxy model to maximize AI inference performance while keeping web services containerized:
* **Physical Host (Ubuntu):** Runs the AI engine (Ollama) natively to ensure direct access to hardware resources (CPU/GPU).
* **Docker Layer:** Contains the isolated web services.
  * Port `3000`: Open WebUI (AI Control Panel & Admin).
  * Port `8080`: Scope2WBS (Teams clone Frontend/Backend).

---

## 🛠️ Step 1: Azure Infrastructure Setup

### 1.1 Create the Virtual Machine (VM)
1. Go to the Azure Portal and create a new **Virtual Machine**.
2. **Operating System:** Ubuntu Server 22.04 LTS.
3. **Size:** We recommend the `Standard_D` family for CPU inference, or `Standard_NC` (N-Series) if GPU acceleration is required.
4. **Authentication:** Configure your SSH key.

### 1.2 Firewall Rules (Network Security Group - NSG)
In the *Networking* section of your VM, ensure the following **Inbound port rules** are added and allowed:
* `22` (TCP) - SSH (Remote access)
* `80` (TCP) - Standard HTTP
* `3000` (TCP) - Open WebUI
* `8080` (TCP) - Scope2WBS Interface
* `11434` (TCP) - Ollama API (Required for internal Azure network communication).

---

## 🧠 Step 2: AI Engine Installation (Native Ollama)

To avoid graphic driver passthrough issues with Docker, we install Ollama directly on the host operating system.

**1. Install Ollama:**
```bash
curl -fsSL [https://ollama.com/install.sh](https://ollama.com/install.sh) | sh
```

2. Configure Ollama to listen for external connections (Host to Docker):
By default, Ollama only listens on localhost. We must open it to the 0.0.0.0 interface so Docker containers can reach it.
```bash

sudo mkdir -p /etc/systemd/system/ollama.service.d
echo -e "[Service]\nEnvironment=\"OLLAMA_HOST=0.0.0.0\"" | sudo tee /etc/systemd/system/ollama.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart ollama
```
3. Download the Qwen model:
```bash

ollama run qwen2.5-coder:7b

(Press Ctrl+D to exit the chat prompt once the download is complete).
```

---

🐳 Step 3: Docker Environment Preparation

1. Install Docker and Docker Compose:
```bash

curl -fsSL [https://get.docker.com](https://get.docker.com) -o get-docker.sh
sudo sh get-docker.sh
sudo apt-get install docker-compose-plugin
```
2. Verify the Internal Network IP:
For Docker to communicate with the host's Ollama engine, we need the IP of Azure's eth0 interface (usually 10.0.0.4).
```bash

ip a
```
(Note this IP for the next step).

---

💬 Step 4: Stack Deployment (Scope2WBS + WebUI)

The entire web layer is managed through docker-compose for easy reproducibility.

1. Configure Environment Variables (.env):
Create a .env file in the root directory of the ProjectHack27-Scope2WBS folder:
Code snippet

MODEL_PROVIDER=openai-compatible
MODEL_API_STYLE=chat-completions
MODEL_NAME=qwen2.5-coder:7b
MODEL_API_KEY=ollama
MODEL_BASE_URL=[http://10.0.0.4:11434/v1](http://10.0.0.4:11434/v1)
PORT=3000

(Make sure to replace 10.0.0.4 with your server's internal IP if it is different).

2. Configure the docker-compose.yml file:
Create or update your compose file to match this exact configuration:
YAML
```bash
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    volumes:
      - open_webui_data:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=[http://10.0.0.4:11434](http://10.0.0.4:11434)
    ports:
      - "3000:8080"
    restart: always

  scope2wbs:
    build: .
    container_name: Scope2WBS
    env_file:
      - .env
    ports:
      - "8080:3000"
    restart: always

volumes:
  open_webui_data:
```
3. Spin up the services:
Build and deploy the containers in the background:
```bash

sudo docker compose up -d --build
```

---

🎯 Step 5: Verification and Usage

Once the containers are running, your services will be available globally at:

    Teams Clone (Scope2WBS): http://[YOUR_AZURE_PUBLIC_IP]:8080

    Admin Panel (Open WebUI): http://[YOUR_AZURE_PUBLIC_IP]:3000

⚡ Performance Notes (Optional: GPU Migration)

Currently, the system runs inference on the CPU. To enable hardware acceleration (e.g., NVIDIA T4 / V100) for real-time AI responses, you must:

    Deploy an Azure VM from the NC-Series family.

    Install the proprietary NVIDIA drivers (sudo apt install nvidia-driver-535).

    Reboot the machine (sudo reboot). Ollama will automatically detect the GPU upon restart and offload the model to VRAM.


***
