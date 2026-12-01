<div align="center">

<img src="https://media1.tenor.com/m/x-n9-0gP_2AAAAAC/glados-portal.gif" width="220" alt="Gllades AI Monitor" />

# 🤖 Gllades — TrueNAS SCALE & Docker Monitoring Bot for Telegram

**Zero-dependency Python monitoring bot (`python:3.12-slim`) turning Telegram into a real-time dashboard and proactive alert center for TrueNAS SCALE and Linux Docker hosts.**

[![Python](https://img.shields.io/badge/Python-3.12--slim-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://hub.docker.com/_/python)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![TrueNAS SCALE](https://img.shields.io/badge/TrueNAS-SCALE-0095D5?style=for-the-badge&logo=truenas&logoColor=white)](https://www.truenas.com/truenas-scale/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![ZFS](https://img.shields.io/badge/ZFS-Pool%20Monitor-1F4E78?style=for-the-badge&logo=linux&logoColor=white)](https://openzfs.org/)

[🇺🇸 English](#-english) • [🇧🇷 Português](#-português)

</div>

---

## 📸 Screenshots

<div align="center">

| 1. Real-Time Server Dashboard | 2. ZFS Pools & Drive Health | 3. Docker Apps & Per-App RAM |
| :---: | :---: | :---: |
| <img width="260" alt="Server Telemetry" src="https://github.com/user-attachments/assets/59d43cda-a120-4c58-a2b1-24cc8568f23a" /> | <img width="260" alt="Pools and Disks" src="https://github.com/user-attachments/assets/adf55496-2d37-4ca7-b2b1-4c30ce0783df" /> | <img width="260" alt="Docker Apps RAM" src="https://github.com/user-attachments/assets/349cdc1c-04e3-473b-b2b6-0a1ba11ca16a" /> |

</div>

---

<a name="-english"></a>

# 🇺🇸 Gllades — TrueNAS SCALE & Docker Monitoring Bot for Telegram

**Gllades** is a zero-dependency Python monitoring bot running directly inside `python:3.12-slim` via Docker Compose. It turns Telegram into a real-time dashboard and proactive alert center for **TrueNAS SCALE** and Linux Docker hosts.

### ✨ Features

| Feature | Description |
| :--- | :--- |
| 📊 **Real-Time Telemetry** | CPU usage bar (`▓▓▓▓▓░░░░░`), CPU package temperature, RAM usage, uptime, live download/upload speeds, cumulative RX/TX traffic, and error/drop stats (`/server` or `/status`). |
| 🗄️ **ZFS Storage Pools** | Tracks used percentage, free space, and total capacity across your configured ZFS pools (`Storage`, `Storage_2`, etc.). |
| 💾 **Drive Health & Temps** | Auto-detects HDDs and SSDs (`/dev/sdX`, `/dev/nvmeX`), capacity, state (`ONLINE` / `ALERT`), and `hwmon` drive temperatures. |
| 🐳 **Docker Apps & RAM** | Lists all containers with state indicators (`🟢 running`, `⏸️ exited`, `🚨 dead/unhealthy`) and real-time RAM usage per app via the Docker Unix socket (`/apps`). |
| ⬆️ **Update Checker** | Compares Docker Hub and GHCR (`ghcr.io`) image digests against running containers, plus checks GitHub releases for new **TrueNAS SCALE** versions (`/updates`). |
| 🚨 **Proactive Alerts** | Notifies you automatically when a ZFS pool exceeds `POOL_WARN_PCT`, CPU/drive temperatures pass `CPU_TEMP_WARN` / `DISK_TEMP_WARN`, a container crashes, or updates become available — plus recovery alerts when resolved. |
| 🔒 **Strict Whitelist** | Only Telegram numeric user IDs listed in `ALLOWED_USERS` can query the bot or receive alerts. |

---

### 📋 Prerequisites

* A **TrueNAS SCALE** server (or Linux host with Docker / Docker Compose).
* Read-only access to host metrics (`/proc`, `/sys`, `/mnt`, `/etc`) and `/var/run/docker.sock`.
* A **Telegram** account.

---

### 🛠️ Step 1: Create Your Bot on Telegram (`@BotFather`)

1. Open Telegram, search for the official **`@BotFather`** bot (with the blue verification badge), and tap **Start**.
2. Send the command:
   ```text
   /newbot
   ```
3. Enter a **display name** for your bot (e.g., `Gllades Server Monitor`).
4. Enter a unique **username** ending in `bot` (e.g., `gllades_nas_bot`).
5. Copy the **HTTP API Token** returned by `@BotFather`:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

> [!IMPORTANT]
> Keep your `BOT_TOKEN` private. Never commit your real token to a public repository.

---

### 🆔 Step 2: Get Your Telegram User ID

1. Search for **`@userinfobot`** or **`@getidsbot`** on Telegram and tap **Start**.
2. Copy your numeric **`Id:`** value (e.g., `7914243274`).

> [!TIP]
> To allow multiple admins, separate IDs with commas: `7914243274,9876543210`.

---

### 🔍 Step 3: Check Your Server Interface & Pool Names

Before starting the bot, check two details on your TrueNAS SCALE shell (or UI):

1. **ZFS Pool names** (e.g., `Storage,Storage_2`) → set in `TARGET_POOLS`.
2. **Primary network interface & IP** (run `ip a` in the TrueNAS shell to see names like `enp3s0`, `eth0`, or `enx...`) → set in `NET_IFACE`, `NET_IP`, `NET_IPV6`, and `NET_MAC`.

---

### 🚀 Step 4: Deploy the Bot

#### Option A — TrueNAS SCALE (Custom App via YAML)

1. Log in to your **TrueNAS SCALE** web UI and go to **Apps** → **Discover Apps**.
2. Click the three dots (`⋮`) in the top-right corner and choose **Install via YAML** (or **Custom App**).
3. Set **Application Name** to `gllades-bot`.
4. Paste the full contents of [`docker-compose.yml`](./docker-compose.yml).
5. Edit the variables under `environment:` to match your setup:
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
6. Click **Save** and wait until the app status shows **Running**.

#### Option B — Linux / Ubuntu / Debian / Portainer

1. Clone this repository:
   ```bash
   git clone [https://github.com/GJRibeiroP/YOUR_REPOSITORY.git](https://github.com/GJRibeiroP/YOUR_REPOSITORY.git)
   cd YOUR_REPOSITORY
   ```
2. Edit `docker-compose.yml` with your token, Telegram ID, pools, and network interface:
   ```bash
   nano docker-compose.yml
   ```
3. Start the container and verify the logs:
   ```bash
   docker compose up -d
   docker compose logs -f
   ```
   Expected output:
   ```text
   Gllades_bot started with active alerts and per-app RAM monitoring!
   ```

---

### 📱 Step 5: Commands & Interactive Dashboard

| Command | Description |
| :--- | :--- |
| `/start`, `/server`, `/status` | Opens the full live telemetry dashboard with inline buttons (`Refresh`, `All`, `Network`, `Pools`, `Disks`, `Apps`, `Check Updates`). |
| `/apps` | Jumps directly to the Docker containers list with per-app RAM usage. |
| `/updates` | Runs an immediate check for Docker image and TrueNAS SCALE updates. |

---

### ⚙️ Environment Variables Reference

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

---
---

<a name="-português"></a>

# 🇧🇷 Gllades — Bot de Monitoramento TrueNAS SCALE & Docker no Telegram

A **Gllades** é um bot de monitoramento leve em Python (zero dependências externas, rodando direto em `python:3.12-slim`) para acompanhar a saúde do seu **TrueNAS SCALE** e containers Docker em tempo real pelo Telegram.

### ✨ Funcionalidades

| Recurso | Descrição |
| :--- | :--- |
| 📊 **Telemetria em Tempo Real** | Uso de CPU com barra visual (`▓▓▓▓▓░░░░░`), temperatura do processador, consumo de RAM, uptime, velocidade instantânea de rede, acumulado RX/TX e erros/drops (`/servidor` ou `/status`). |
| 🗄️ **Monitoramento de Pools ZFS** | Acompanha porcentagem usada, espaço livre e capacidade total dos pools configurados (`Storage`, `Storage_2`, etc.). |
| 💾 **Saúde e Temperatura dos Discos** | Detecta automaticamente HDDs e SSDs (`/dev/sdX`, `/dev/nvmeX`), capacidade, estado (`ONLINE` / `ALERTA`) e temperatura via `hwmon`. |
| 🐳 **Apps Docker e RAM por App** | Lista todos os containers com status (`🟢 running`, `⏸️ exited`, `🚨 dead/unhealthy`) e consumo real de memória RAM individual via socket do Docker (`/apps`). |
| ⬆️ **Verificador de Atualizações** | Compara digests das imagens locais com o Docker Hub e GHCR (`ghcr.io`), além de verificar novas versões do **TrueNAS SCALE** no GitHub (`/atualizacoes`). |
| 🚨 **Alertas Proativos** | Envia notificações automáticas quando um pool ultrapassa `POOL_WARN_PCT`, a temperatura de CPU/disco sobe demais, algum app falha ou há atualizações disponíveis — avisando também quando o problema é normalizado. |
| 🔒 **Controle de Acesso** | Apenas os IDs numéricos autorizados em `ALLOWED_USERS` conseguem consultar o bot ou receber alertas. |

---

### 📋 Pré-requisitos

* Um servidor **TrueNAS SCALE** (ou host Linux com Docker / Docker Compose).
* Acesso somente leitura às métricas do host (`/proc`, `/sys`, `/mnt`, `/etc`) e ao `/var/run/docker.sock`.
* Uma conta no **Telegram**.

---

### 🛠️ Passo 1: Criar o Bot no Telegram (`@BotFather`)

1. Abra o Telegram, procure pelo bot oficial **`@BotFather`** (com selo de verificação azul) e clique em **Começar**.
2. Envie o comando:
   ```text
   /newbot
   ```
3. Digite o **nome de exibição** do bot (exemplo: `Gllades Server Monitor`).
4. Digite o **nome de usuário (username)** terminando obrigatoriamente com `bot` (exemplo: `gllades_nas_bot`).
5. Copie o **Token HTTP API** retornado:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

> [!IMPORTANT]
> Mantenha seu `BOT_TOKEN` em segredo. Nunca envie seu token real para um repositório público.

---

### 🆔 Passo 2: Descobrir o seu ID do Telegram

1. No Telegram, procure por **`@userinfobot`** ou **`@getidsbot`** e clique em **Começar**.
2. Copie o número do campo **`Id:`** (exemplo: `7914243274`).

> [!TIP]
> Para autorizar mais de um administrador, separe os IDs por vírgula: `7914243274,9876543210`.

---

### 🔍 Passo 3: Conferir Interface de Rede e Nomes dos Pools

Antes de iniciar o bot, confira dois dados no shell (ou painel) do seu TrueNAS SCALE:

1. **Nomes dos Pools ZFS** (ex.: `Storage,Storage_2`) → informe em `TARGET_POOLS`.
2. **Interface de rede principal e IP** (execute `ip a` no shell do TrueNAS para ver nomes como `enp3s0`, `eth0` ou `enx...`) → informe em `NET_IFACE`, `NET_IP`, `NET_IPV6` e `NET_MAC`.

---

### 🚀 Passo 4: Instalar e Rodar o Bot

#### Opção A — No TrueNAS SCALE (via Custom App / YAML)

1. Acesse o painel web do **TrueNAS SCALE** e vá em **Apps** → **Discover Apps**.
2. No canto superior direito, clique nos três pontinhos (`⋮`) e escolha **Install via YAML** (ou **Custom App**).
3. Em **Application Name**, digite `gllades-bot`.
4. Cole todo o conteúdo do arquivo [`docker-compose.yml`](./docker-compose.yml).
5. Edite as variáveis em `environment:` conforme o seu servidor:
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
6. Clique em **Save** e aguarde o status do app mudar para **Running**.

#### Opção B — Em Linux / Ubuntu / Debian / Portainer

1. Clone este repositório:
   ```bash
   git clone [https://github.com/GJRibeiroP/SEU_REPOSITORIO.git](https://github.com/GJRibeiroP/SEU_REPOSITORIO.git)
   cd SEU_REPOSITORIO
   ```
2. Edite o `docker-compose.yml` com seu token, ID do Telegram, pools e interface de rede:
   ```bash
   nano docker-compose.yml
   ```
3. Inicie o container e verifique os logs:
   ```bash
   docker compose up -d
   docker compose logs -f
   ```
   Saída esperada:
   ```text
   Gllades_bot started with active alerts and per-app RAM monitoring!
   ```

---

### 📱 Passo 5: Comandos e Painel Interativo

| Comando | Descrição |
| :--- | :--- |
| `/start`, `/servidor`, `/status` | Abre o painel completo de telemetria com botões inline (`Atualizar`, `Tudo`, `Rede`, `Pools`, `HDs`, `Apps`, `Checar Atualizações`). |
| `/apps` | Vai direto para a lista de containers Docker com o consumo individual de RAM. |
| `/atualizacoes` | Executa na hora a verificação de atualizações de imagens Docker e do TrueNAS SCALE. |

---

### ⚙️ Referência das Variáveis de Ambiente

| Variável | Padrão | Descrição |
| :--- | :--- | :--- |
| `BOT_NAME` | `Gllades_bot` | Nome exibido nos cabeçalhos e alertas |
| `BOT_TOKEN` | *(obrigatório)* | Token da API do bot gerado no `@BotFather` |
| `ALLOWED_USERS` | *(obrigatório)* | IDs numéricos do Telegram autorizados, separados por vírgula |
| `TARGET_POOLS` | `Storage,Storage_2` | Nomes dos pools ZFS montados em `/mnt`, separados por vírgula |
| `NET_IFACE` | `eth0` | Interface de rede principal monitorada |
| `POOL_WARN_PCT` | `85` | Porcentagem de uso do pool para disparar alerta de espaço |
| `CPU_TEMP_WARN` | `80` | Temperatura limite da CPU (°C) para alerta de aquecimento |
| `DISK_TEMP_WARN` | `50` | Temperatura limite dos discos (°C) para alerta |
| `CHECK_INTERVAL_SEC` | `60` | Intervalo em segundos da verificação automática de saúde |
| `UPDATE_CHECK_HOURS` | `6` | Intervalo em horas entre verificações automáticas de atualização |
| `ALERT_COOLDOWN_MIN` | `60` | Tempo mínimo em minutos antes de repetir um alerta ativo |
