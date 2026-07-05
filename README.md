# Home-Lab Ollama Workstation + LAN Web GUI

**Repository title:** Home-Lab Ollama Workstation + LAN Web GUI  
**Repository description:** A privacy-safe guide for building a local Ubuntu-based Ollama LLM workstation with Docker/Open WebUI, shared LAN model access, Windows/Linux client setup, health checks, and recovery notes.

> **Public repo note:** This README is intentionally sanitized. It does not include private usernames, real LAN IP addresses, SSH details, serial numbers, router details, passwords, or personal machine names. Replace every `<PLACEHOLDER>` with your own values.

---

## 1. What This Project Is

This project documents how to turn one strong Linux workstation into a private local LLM worker for a home lab, small office, classroom, makerspace, or offline AI setup.

The basic idea is:

- Install Ubuntu LTS on a workstation-class computer.
- Install NVIDIA drivers if using NVIDIA GPUs.
- Install Ollama as the local model runtime.
- Store the large models on the workstation, not on every client PC.
- Expose Ollama safely on the local network only.
- Run a browser GUI such as Open WebUI on the workstation.
- Let other trusted PCs use the same models through a browser or the Ollama CLI.

The end result is a single shared local AI server. The heavy machine does the model work. Other PCs become lightweight control screens.

---

## 2. What We Built

The original working build used a workstation-class HP Z8 G4-style machine with Ubuntu 24.04 LTS, Ollama, Docker, and a web GUI. The exact private network details have been removed, but the reference class of system was:

| Area | Reference build style |
|---|---|
| Operating system | Ubuntu 24.04 LTS |
| CPU class | Multi-core workstation/server CPU, roughly 24 cores / 48 threads in the reference system |
| Memory class | Large ECC RAM pool, roughly 250 GiB in the reference system |
| GPU class | NVIDIA GPUs with enough VRAM for local model acceleration |
| Network | Wired LAN preferred; 2.5 GbE or 10 GbE is excellent |
| Storage | Large model/project storage plus optional fast scratch storage |
| Runtime | Ollama |
| GUI | Open WebUI or similar browser-based front end |
| Clients | Windows, Linux, Raspberry Pi, laptop, tablet, or any browser-capable trusted LAN device |

This is not limited to one exact workstation. A smaller system can still run smaller models. A larger system can run more models, more users, or bigger quantized models.

---

## 3. What It Can Do

Once working, this setup can:

- Run local LLMs without sending prompts to a cloud service.
- Keep the big model downloads on one central machine.
- Let other PCs use the models without downloading them locally.
- Provide a ChatGPT-style web interface on the home LAN.
- Let Windows PowerShell, Linux shells, Python apps, C# apps, and other tools call the Ollama API.
- Run different model types such as:
  - general chat models,
  - reasoning models,
  - coding models,
  - small fast fallback models,
  - embedding models for search/RAG.
- Keep everything LAN-only for privacy and safety.
- Make it easier to rebuild the setup later by giving this README and your current system outputs to GPT or another assistant.

---

## 4. Why Ubuntu 24.04 LTS

Ubuntu 24.04 LTS is a good base for this kind of worker because it is stable, widely supported, and friendly to the tools normally needed for local AI work:

- NVIDIA drivers
- CUDA-related workloads
- Docker
- Ollama
- Python tools
- SSH administration
- server-style maintenance
- long-term security updates

Recommended policy:

- Stay on Ubuntu `24.04.x` unless you intentionally decide to upgrade later.
- Apply normal security and package updates.
- Reboot only when needed for kernel, driver, or service updates.
- Keep the system boring and stable. The LLM worker should be reliable.

---

## 5. Sanitized Network Placeholders

Use your own real values when setting this up. Do not commit those real values to a public repo.

| Placeholder | Meaning | Example only |
|---|---|---|
| `<WORKER_HOSTNAME>` | Linux hostname of the LLM workstation | `llm-worker` |
| `<WORKER_MDNS_NAME>` | `.local` name if mDNS works | `llm-worker.local` |
| `<WORKER_LAN_IP>` | LAN IP address of the workstation | `192.168.1.50` |
| `<LAN_CIDR>` | Your trusted local subnet | `192.168.1.0/24` |
| `<LINUX_USER>` | Your Linux login user | `youruser` |
| `<MODEL_STORAGE>` | Optional custom model path | `/data/ollama/models` |

Use the direct IP if the `.local` name does not work.

---

## 6. High-Level Architecture

```text
                    Trusted LAN only
                          |
       -----------------------------------------
       |                  |                    |
   Windows PC        Linux laptop        Raspberry Pi
       |                  |                    |
       |        Browser / Ollama CLI / API      |
       -------------------- LAN -----------------
                          |
                          v
              Ubuntu LLM Workstation
                          |
          --------------------------------
          |                              |
       Ollama                       Web GUI
   port 11434                     port 8080
   LAN-only                    browser access
          |
      Local models
```

The model files stay on the workstation. Other machines send prompts and receive responses.

---

## 7. Main URLs

Replace the placeholders with your own LAN values.

```text
Ollama by hostname:
http://<WORKER_MDNS_NAME>:11434

Ollama by direct IP:
http://<WORKER_LAN_IP>:11434

Web GUI:
http://<WORKER_LAN_IP>:8080
```

A quick browser health check for Ollama:

```text
http://<WORKER_LAN_IP>:11434/
```

Expected response:

```text
Ollama is running
```

---

## 8. What We Did to Get It Working

The working pattern was:

1. Installed Ubuntu 24.04 LTS on the workstation.
2. Updated the system packages.
3. Installed and verified NVIDIA drivers.
4. Prepared storage for models, projects, Docker data, and scratch work.
5. Installed Ollama.
6. Verified Ollama locally with `curl http://127.0.0.1:11434/`.
7. Configured Ollama to listen on the LAN, not only localhost.
8. Allowed access only from the trusted LAN.
9. Pulled local models with `ollama pull`.
10. Tested from a Windows PC by setting `OLLAMA_HOST`.
11. Installed Docker.
12. Started Open WebUI with Docker.
13. Pointed Open WebUI at the local Ollama server.
14. Opened the web GUI from other PCs in the house.
15. Confirmed that remote PCs could use the workstation's models without installing those models locally.

---

## 9. Base Ubuntu Setup

On the workstation:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl git ca-certificates gnupg lsb-release openssh-server avahi-daemon
```

Enable SSH if desired:

```bash
sudo systemctl enable --now ssh
```

Check the machine identity and IP:

```bash
hostname
hostname -I
ip -br addr
```

---

## 10. NVIDIA Driver Check

Install NVIDIA drivers using Ubuntu's normal driver tooling, then reboot if needed.

Check the GPU after reboot:

```bash
nvidia-smi
```

If `nvidia-smi` shows the GPUs and driver version, the basic GPU path is working.

---

## 11. Optional Storage Layout

A helpful layout for a workstation LLM server is:

```text
/data
  Persistent models, projects, Docker data, datasets, results

/fast
  Temporary files, builds, cache, scratch experiments
```

Example folders:

```bash
sudo mkdir -p /data/ollama/models /data/projects /data/results /fast/tmp /fast/build
```

If using a custom Ollama model path, make sure the `ollama` service user can read and write it:

```bash
sudo chown -R ollama:ollama /data/ollama
```

> RAID0 note: RAID0 is fast but not redundant. Back up anything important somewhere else.

---

## 12. Install Ollama

Install Ollama on the workstation:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Check it locally:

```bash
curl http://127.0.0.1:11434/
```

Expected:

```text
Ollama is running
```

Check the service:

```bash
systemctl status ollama --no-pager
```

View logs if needed:

```bash
journalctl -e -u ollama
```

---

## 13. Configure Ollama for LAN Access

By default, Ollama may listen only on localhost. For other trusted machines on the LAN to use it, configure the service bind address.

Create a systemd override:

```bash
sudo systemctl edit ollama
```

Add:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

Optional custom model directory:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_MODELS=/data/ollama/models"
```

Reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Confirm listening state:

```bash
ss -lntp | grep 11434
```

Test locally:

```bash
curl http://127.0.0.1:11434/
```

Test from another trusted PC:

```text
http://<WORKER_LAN_IP>:11434/
```

---

## 14. Firewall Safety

Do not expose Ollama directly to the internet. Allow only the trusted LAN.

If using UFW:

```bash
sudo ufw allow from <LAN_CIDR> to any port 11434 proto tcp
```

For the web GUI port:

```bash
sudo ufw allow from <LAN_CIDR> to any port 8080 proto tcp
```

Do not port-forward `11434` from your router to the internet.

Safe:

```text
Trusted LAN PC -> LLM workstation -> Ollama
```

Unsafe:

```text
Internet -> router port forward -> Ollama 11434
```

---

## 15. Pull Models

Start with a small model first so testing is quick:

```bash
ollama pull llama3.2:3b
ollama run llama3.2:3b
```

Then add larger models as your hardware allows:

```bash
ollama pull mistral:7b
ollama pull qwen2.5-coder:32b
ollama pull llama3.3:70b
```

Useful checks:

```bash
ollama list
ollama ps
```

`ollama ps` helps show whether a running model is loaded on CPU, GPU, or mixed CPU/GPU.

---

## 16. Windows Client Setup

Install the Ollama client on Windows if you want CLI access from that PC.

Temporary PowerShell setting for the current session:

```powershell
$env:OLLAMA_HOST="http://<WORKER_LAN_IP>:11434"
ollama list
ollama run llama3.2:3b
```

Permanent user setting:

```powershell
setx OLLAMA_HOST "http://<WORKER_LAN_IP>:11434"
```

Close and reopen PowerShell, then test:

```powershell
ollama list
ollama run llama3.2:3b
```

Undo the permanent user setting later:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_HOST", $null, "User")
```

Important rule:

```text
Correct:
http://<WORKER_LAN_IP>:11434

Wrong:
http://<WORKER_LAN_IP>:11434/api
```

`OLLAMA_HOST` should be the base server URL only. The Ollama CLI adds API paths itself.

---

## 17. Linux / Raspberry Pi Client Setup

Temporary shell setting:

```bash
export OLLAMA_HOST=http://<WORKER_LAN_IP>:11434
ollama list
ollama run llama3.2:3b
```

Permanent Bash setting:

```bash
echo 'export OLLAMA_HOST=http://<WORKER_LAN_IP>:11434' >> ~/.bashrc
source ~/.bashrc
```

Localhost warning:

```text
127.0.0.1 means "this machine."
```

From a Raspberry Pi, `http://127.0.0.1:11434` means the Raspberry Pi itself, not the LLM workstation. Use the workstation LAN IP instead.

---

## 18. Raw API Test

Non-streaming generate request:

```bash
curl http://<WORKER_LAN_IP>:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{"model":"llama3.2:3b","prompt":"Say hello from the local LLM worker.","stream":false}'
```

List models through the API:

```bash
curl http://<WORKER_LAN_IP>:11434/api/tags
```

---

## 19. Install Docker

Install Docker Engine using the official Docker instructions for Ubuntu, or your distribution's preferred method.

After installation, verify Docker:

```bash
docker --version
sudo docker run hello-world
```

Optional: allow your user to run Docker without `sudo`:

```bash
sudo usermod -aG docker $USER
```

Log out and back in after changing Docker group membership.

---

## 20. Run Open WebUI

Run Open WebUI on the workstation and point it to the local Ollama server.

Recommended Docker command using host networking:

```bash
docker run -d \
  --network host \
  -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

Open from another trusted LAN device:

```text
http://<WORKER_LAN_IP>:8080
```

The browser device does not need to download the models. The workstation keeps the models and performs inference.

---

## 21. Model Selection Guide

Use models that fit your hardware. The exact model names change over time, so treat this table as a practical pattern rather than a fixed requirement.

| Need | Example model type |
|---|---|
| Fast endpoint test | small 3B model |
| Fast everyday chat | 7B to 12B model |
| Coding help | coder-tuned 14B to 32B model |
| Heavy reasoning | 32B to 70B reasoning model |
| General heavy assistant | 70B-class general model |
| Search/RAG | embedding model |

Recommended first test:

```bash
ollama run llama3.2:3b
```

Then test bigger models after the network and GUI are proven.

---

## 22. Health Check Commands

Run these on the workstation:

```bash
echo "=== STORAGE ==="
df -hT / /data /fast 2>/dev/null || df -hT /

echo "=== RAID ==="
cat /proc/mdstat

echo "=== NETWORK ==="
ip -br addr

echo "=== GPU ==="
nvidia-smi

echo "=== DOCKER ==="
docker info 2>/dev/null | grep -i "Docker Root Dir" || true

echo "=== OLLAMA ==="
curl http://127.0.0.1:11434/
OLLAMA_HOST=http://127.0.0.1:11434 ollama list
OLLAMA_HOST=http://127.0.0.1:11434 ollama ps
```

From a client PC:

```text
http://<WORKER_LAN_IP>:11434/
http://<WORKER_LAN_IP>:8080
```

---

## 23. Troubleshooting

### IP works but `.local` name does not

Use the IP address directly. The `.local` name depends on mDNS/Avahi/Bonjour support and may not work on every client.

```text
Use:
http://<WORKER_LAN_IP>:11434

Instead of:
http://<WORKER_MDNS_NAME>:11434
```

### `ollama list` shows only local models on Windows

The Windows client is probably talking to the local Windows Ollama service instead of the workstation.

Set:

```powershell
$env:OLLAMA_HOST="http://<WORKER_LAN_IP>:11434"
ollama list
```

### `OLLAMA_HOST` includes `/api`

Wrong:

```text
http://<WORKER_LAN_IP>:11434/api
```

Correct:

```text
http://<WORKER_LAN_IP>:11434
```

### Remote client cannot connect

On the workstation:

```bash
curl http://127.0.0.1:11434/
ss -lntp | grep 11434
sudo systemctl status ollama --no-pager
```

If Ollama is only listening on `127.0.0.1`, fix the systemd override so it listens on `0.0.0.0:11434` for LAN access.

### The GUI loads but has no models

Check that Open WebUI is pointed at the correct Ollama base URL:

```text
http://127.0.0.1:11434
```

when Open WebUI runs on the same host as Ollama.

---

## 24. Security Checklist

Before publishing or exposing this project, confirm:

- [ ] No real LAN IP addresses are committed.
- [ ] No real usernames are committed.
- [ ] No passwords, keys, tokens, browser cookies, or API keys are committed.
- [ ] No screenshots include browser profiles, email addresses, router pages, or private paths.
- [ ] Ollama port `11434` is LAN-only.
- [ ] Open WebUI is LAN-only unless protected by a proper VPN/reverse proxy/auth setup.
- [ ] Important data is backed up outside RAID0 scratch or model storage.
- [ ] The README uses placeholders where public readers need to substitute their own values.

---

## 25. How to Use This Repo With GPT

This repo is meant to be practical. It is completely reasonable to use GPT or another assistant while setting it up or recovering it later.

A good prompt to use with this README:

```text
I am setting up a private LAN-only Ollama workstation using this README.
My worker OS is: <OS_VERSION>
My worker hostname is: <WORKER_HOSTNAME>
My worker LAN IP is: <WORKER_LAN_IP>
My client OS is: <CLIENT_OS>
The command that failed was: <COMMAND>
The exact output was:
<PASTE_OUTPUT>

Please help me diagnose the next safest step without exposing Ollama to the internet.
```

For recovery later, give GPT:

- this README,
- your current `ip -br addr` output,
- `ss -lntp | grep 11434`,
- `systemctl status ollama --no-pager`,
- `docker ps`,
- `ollama list`,
- the client command that failed,
- the exact error text.

Do not paste passwords, private keys, router admin pages, or tokens.

---

## 26. Suggested Repository Files

```text
README.md
LICENSE
notes/
  sanitized-system-profile.md
scripts/
  health-check.sh
  install-open-webui.sh
  client-test.ps1
  client-test.sh
```

Optional future additions:

- a one-screen health-check script,
- a Windows client setup script,
- a Linux client setup script,
- a sanitized PDF system profile,
- screenshots with no private data visible.

---

## 27. Final Working Pattern

When everything is correct:

```text
Ubuntu workstation:
  Ollama is running.
  Models are installed on the workstation.
  Ollama listens on LAN port 11434.
  Open WebUI runs on the workstation.
  The web GUI is reachable from trusted LAN devices.

Client PCs:
  Browser opens the web GUI.
  Optional Ollama CLI points to the workstation with OLLAMA_HOST.
  Clients do not need local copies of the big models.

Security:
  Nothing is port-forwarded directly to the internet.
  LAN-only access is used by default.
```

Main user-facing URLs after replacing placeholders:

```text
Ollama:
http://<WORKER_LAN_IP>:11434

Web GUI:
http://<WORKER_LAN_IP>:8080
```

Main Windows test:

```powershell
$env:OLLAMA_HOST="http://<WORKER_LAN_IP>:11434"
ollama list
ollama run llama3.2:3b
```

If that works, the shared local LLM worker is online.

---

## 28. Sources and Useful Documentation

These are useful upstream documentation pages to check because install commands and options can change over time:

- Ollama Linux documentation: https://docs.ollama.com/linux
- Ollama FAQ / network exposure notes: https://docs.ollama.com/faq
- Open WebUI documentation: https://docs.openwebui.com/
- Open WebUI environment variables: https://docs.openwebui.com/reference/env-configuration/
- Docker Engine install documentation: https://docs.docker.com/engine/install/

---

## 29. Credits / Project Note

This guide was created from a real working local LLM workstation build, then sanitized for public use. The purpose is to help other users build a similar private AI worker or to give this repo back to GPT later and quickly rebuild/troubleshoot the setup.

The core lesson: put the heavy models on one strong Ubuntu workstation, keep the server private to the LAN, and give every trusted PC a simple browser GUI.
