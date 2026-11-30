# 🤖 Gllades — TrueNAS SCALE & Docker Monitoring Bot for Telegram

**Gllades** is a zero-dependency Python monitoring bot running directly inside `python:3.12-slim` via Docker Compose. It turns Telegram into a real-time dashboard and proactive alert center for **TrueNAS SCALE** and Linux Docker hosts.

---

## ✨ Features

- 📊 **Real-Time Telemetry (`/server` or `/status`):**
  - CPU usage bar (`▓▓▓▓▓░░░░░`), CPU package temperature, RAM usage, and system uptime.
  - Live download/upload network rates, cumulative RX/TX traffic, packet counters, and error/drop stats.
- 🗄️ **ZFS Storage Pool Monitoring:**
  - Tracks used percentage, free space, and total capacity across your configured ZFS pools (`Storage`, `Storage_2`, etc.).
- 💾 **Physical Drive Health & Temperatures:**
  - Auto-detects HDDs and SSDs (`/dev/sdX`, `/dev/nvmeX`), capacity, state (`ONLINE` / `ALERT`), and `hwmon` drive temperatures.
- 🐳 **Docker Apps & Per-Container RAM (`/apps`):**
  - Lists all containers with state indicators (`🟢 running`, `⏸️ exited`, `🚨 dead/unhealthy`) and real-time RAM consumption per app via the Docker Unix socket.
- ⬆️ **Update Checker (`/updates`):**
  - Checks Docker Hub and GHCR (`ghcr.io`) image digests against running containers, plus checks GitHub releases for new **TrueNAS SCALE** versions.
- 🚨 **Proactive Push Alerts with Cooldown & Recovery Notifications:**
  - Automatically notifies you when a ZFS pool exceeds `POOL_WARN_PCT`, CPU/drive temperatures pass `CPU_TEMP_WARN` / `DISK_TEMP_WARN`, a container crashes, or updates become available — and sends a recovery message once things return to normal.
- 🔒 **Strict Whitelist Access Control:**
  - Only Telegram numeric user IDs listed in `ALLOWED_USERS` can query the bot or receive alerts.

---

## 📋 Prerequisites

1. A **TrueNAS SCALE** server (or Linux host with Docker / Docker Compose).
2. Read-only access to host metrics (`/proc`, `/sys`, `/mnt`, `/etc`) and `/var/run/docker.sock`.
3. A **Telegram** account.

---

## 🛠️ Step 1: Create Your Bot on Telegram (`@BotFather`)

1. Open Telegram and search for **`@BotFather`** (verified with the blue checkmark).
2. Tap **Start** (or send `/start`).
3. Send the command:
   ```text
   /newbot
   ```
4. Enter a **display name** for your bot (e.g., `Gllades Server Monitor`).
5. Enter a **unique username** ending in `bot` (e.g., `gllades_nas_bot`).
6. Copy the **HTTP API Token** returned by `@BotFather`:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
   Save this value for `BOT_TOKEN`.

---

## 🆔 Step 2: Get Your Telegram User ID

1. Search for **`@userinfobot`** or **`@getidsbot`** on Telegram.
2. Tap **Start** (or send `/start`).
3. Copy the numeric **`Id:`** value (e.g., `7914243274`).
   > 💡 *Tip:* To allow multiple admins, separate IDs with commas: `7914243274,9876543210`.

---

## 🔍 Step 3: Check Your Server Interface & Pool Names

Before starting the bot, check two details on your TrueNAS SCALE shell (or UI):
1. **ZFS Pool names** (e.g., `Storage,Storage_2`) → set in `TARGET_POOLS`.
2. **Primary network interface & IP** (run `ip a` in the TrueNAS shell to see names like `enp3s0`, `eth0`, or `enx...`) → set in `NET_IFACE`, `NET_IP`, `NET_IPV6`, and `NET_MAC`.

---

## 🚀 Step 4: Deploy the Bot

### Option A — TrueNAS SCALE (Custom App via YAML)

1. Log in to your **TrueNAS SCALE** web UI.
2. Navigate to **Apps** → **Discover Apps**.
3. Click the three dots (`⋮`) in the top-right corner and choose **Install via YAML** (or **Custom App**).
4. Set **Application Name** to `gllades-bot`.
5. Paste the full contents of [`docker-compose.yml`](./docker-compose.yml).
6. Edit the variables under `environment:` to match your setup:
   ```yaml
   environment:
     - BOT_NAME=Gllades_bot
     - BOT_TOKEN=1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
     - ALLOWED_USERS=7914243274
     - TARGET_POOLS=Storage,Storage_2
     - NET_IFACE=eth0
     - NET_IP=192.168.1.100/24
     - POOL_WARN_PCT=85
     - CPU_TEMP_WARN=80
     - DISK_TEMP_WARN=50
     - CHECK_INTERVAL_SEC=60
     - UPDATE_CHECK_HOURS=6
     - ALERT_COOLDOWN_MIN=60
     - TZ=America/Sao_Paulo
   ```
7. Click **Save** and wait until the app status shows **Running**.

### Option B — Linux / Ubuntu / Debian / Portainer

1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git)
   cd YOUR_REPOSITORY
   ```
2. Edit `docker-compose.yml` with your token, Telegram ID, pools, and network interface:
   ```bash
   nano docker-compose.yml
   ```
3. Start the container:
   ```bash
   docker compose up -d
   ```
4. Verify the logs:
   ```bash
   docker compose logs -f
   ```
   Expected output:
   ```text
   Gllades_bot started with active alerts and per-app RAM monitoring!
   ```

---

## 📱 Step 5: Commands & Interactive Dashboard

Open a chat with your bot on Telegram and send `/start`:

- `/start`, `/server`, or `/status` — Opens the full live telemetry dashboard with inline buttons (`Refresh`, `All`, `Network`, `Pools`, `Disks`, `Apps`, `Check Updates`).
- `/apps` — Jumps directly to the Docker containers list with per-app RAM usage.
- `/updates` — Runs an immediate check for Docker image and TrueNAS SCALE updates.

---

## ⚙️ Environment Variables Reference

| Variable | Default | Description |
| :--- | :--- | :--- |
| `BOT_NAME` | `Gllades_bot` | Display name shown in headers and alerts |
| `BOT_TOKEN` | *(required)* | Telegram Bot API token from `@BotFather` |
| `ALLOWED_USERS` | *(required)* | Comma-separated Telegram user IDs allowed to access the bot |
| `TARGET_POOLS` | `Storage,Storage_2` | Comma-separated ZFS pool names mounted under `/mnt` |
| `NET_IFACE` | `eth0` | Primary network interface to monitor |
| `POOL_WARN_PCT` | `85` | Pool usage percentage threshold for storage alerts |
| `CPU_TEMP_WARN` | `80` | CPU temperature threshold (°C) for overheating alerts |
| `DISK_TEMP_WARN` | `50` | Drive temperature threshold (°C) for disk alerts |
| `CHECK_INTERVAL_SEC` | `60` | Background health check interval in seconds |
| `UPDATE_CHECK_HOURS` | `6` | Interval in hours between automatic update checks |
| `ALERT_COOLDOWN_MIN` | `60` | Minimum minutes before repeating an active alert |

<img width="768" height="1376" alt="image" src="https://github.com/user-attachments/assets/59d43cda-a120-4c58-a2b1-24cc8568f23a" />

<img width="768" height="1376" alt="image" src="https://github.com/user-attachments/assets/adf55496-2d37-4ca7-b2b1-4c30ce0783df" />

<img width="768" height="1376" alt="image" src="https://github.com/user-attachments/assets/349cdc1c-04e3-473b-b2b6-0a1ba11ca16a" />

_____________________________________________________________________________________________________________
# 🤖 Gllades — Bot de Monitoramento TrueNAS SCALE & Docker no Telegram

A **Gllades** é um bot de monitoramento leve em Python (zero dependências externas, rodando direto em `python:3.12-slim`) para acompanhar a saúde do seu **TrueNAS SCALE** e containers Docker em tempo real pelo Telegram.

---

## ✨ Funcionalidades

- 📊 **Telemetria em Tempo Real (`/servidor` ou `/status`):** uso de CPU com barra visual, temperatura do processador, consumo de RAM, uptime e tráfego de rede (velocidade instantânea, acumulado RX/TX, pacotes e erros/drops).
- 🗄️ **Monitoramento de Pools ZFS:** acompanha porcentagem usada, espaço livre e capacidade total dos pools configurados (`Storage`, `Storage_2`, etc.).
- 💾 **Saúde e Temperatura dos Discos:** detecta automaticamente HDDs e SSDs (`/dev/sdX`, `/dev/nvmeX`), capacidade, estado (`ONLINE` / `ALERTA`) e temperatura via `hwmon`.
- 🐳 **Apps Docker e RAM por Container (`/apps`):** lista todos os containers com status e consumo real de memória RAM individual via socket do Docker.
- ⬆️ **Verificador de Atualizações (`/atualizacoes`):** compara digests das imagens locais com o Docker Hub e GHCR (`ghcr.io`), além de verificar novas versões do **TrueNAS SCALE** no GitHub.
- 🚨 **Alertas Proativos:** envia notificações automáticas quando um pool ultrapassa `POOL_WARN_PCT`, a temperatura de CPU/disco sobe demais, algum app falha ou há atualizações disponíveis — avisando também quando o problema é normalizado.

---

## 🛠️ Passo a Passo de Instalação

1. **Crie o bot no Telegram:** abra o **`@BotFather`**, envie `/newbot`, escolha o nome e o username terminando em `bot` e copie o `BOT_TOKEN`.
2. **Pegue seu ID numérico:** abra o **`@userinfobot`** ou **`@getidsbot`**, envie `/start` e copie o número em `Id:` para usar em `ALLOWED_USERS`.
3. **Instale no TrueNAS SCALE:** vá em **Apps → Discover Apps → ⋮ → Install via YAML**, dê o nome `gllades-bot`, cole o `docker-compose.yml` preenchido com seu token, IDs, nomes dos pools (`TARGET_POOLS`) e interface de rede (`NET_IFACE`) e clique em **Save**.
4. **Use no Telegram:** envie `/start` ou `/servidor` e navegue pelos botões (`Atualizar`, `Tudo`, `Rede`, `Pools`, `HDs`, `Apps`, `Checar Atualizações`).
