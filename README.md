# Odysseus 🚀

A premium, local-first personal AI assistant workspace designed to bring the capabilities of ChatGPT and Claude into a private, self-hosted, and secure environment. 

This repository is a specialized fork of Odysseus, optimized for **reverse-proxy subpath deployments**, **seamless PWA performance**, **dynamic service worker cache-busting**, and **secure external SSL/TLS access**.

```
──────────────────────────────────────────────────────────────────────────
   ⊹ ࣪ ˖ ૮( ˶ᵔ ᵕ ᵔ˶ )っ  Odysseus Personal AI Workspace — Subpath Edition
──────────────────────────────────────────────────────────────────────────
```

---

## 🗺️ Visual Architecture & Network Topology

Odysseus can be deployed directly behind standard Nginx reverse proxies, even sharing an IP and port with VNC servers, Guacamole, and other VPS services via Layer 4 SNI pre-reading.

### Reverse Proxy & Routing Flow (L4/L7)
```mermaid
graph TD
    Client[📱 Mobile PWA / Browser client] -->|HTTPS Port 443| NginxL4{Nginx Layer 4 Stream<br>ssl_preread on}
    
    %% L4 routing
    NginxL4 -->|SNI: malikvps.duckdns.org| HTTPS_Backend[Nginx L7 HTTPS Server<br>Port 8443]
    NginxL4 -->|Default / No SNI| VNC_Tunnel[FRP VNC Tunnel<br>Port 5900]
    
    %% L7 routing
    HTTPS_Backend -->|Path: /odysseus/| Uvicorn[Uvicorn / FastAPI Container<br>Port 7000]
    HTTPS_Backend -->|Path: /guacamole/| Guacamole[Guacamole Container<br>Port 11434]
    HTTPS_Backend -->|Path: /vnc/| VncHost[VNC Web Client<br>Port 2031]
    HTTPS_Backend -->|Path: /audiobookshelf/| Audiobookshelf[Audiobookshelf Container<br>Port 8083]
    
    %% Local Host Mounts
    Uvicorn -->|Read-Only Mount| HostHome[/home/ubuntu2]
    Uvicorn -->|Read-Write Mount| HostFiles[/home/ubuntu2/Files]
```

---

## ⚡ What's Different in This Fork?

This version resolves key integration and deployment hurdles present in the upstream project:

### 1. Robust Subpath Deployment (`/odysseus/`)
* **The Problem:** The upstream project assumes it is running at the domain root (`/`). Deploying it on a subpath behind a reverse proxy (e.g., `https://domain.com/odysseus/`) breaks asset resolution, absolute redirects, and API endpoints.
* **Our Solution:** Integrated dynamic base-pathing powered by the `ODYSSEUS_BASE_PATH` environment variable. The app automatically rewrites URLs and static routes at runtime to serve files cleanly under `/odysseus`.

### 2. FastAPI/Uvicorn Proxy Header Trust (HTTPS Redirect Fix)
* **The Problem:** When running behind Nginx SSL termination, Uvicorn (FastAPI's server) is unaware that the client connected via `https://` (since the internal proxy connection uses `http://`). This causes FastAPI to generate absolute redirect URLs over `http://`, dropping the user connection back to insecure HTTP.
* **Our Solution:** Configured Uvicorn inside the `Dockerfile` with `--proxy-headers` and `--forwarded-allow-ips "*"` flags. The app now trusts `X-Forwarded-Proto` and correctly serves all redirects over HTTPS.

### 3. Automated PWA Cache-Busting
* **The Problem:** PWAs rely on a Service Worker (`sw.js`). When JavaScript files or templates are updated, mobile browsers continue to serve the stale cached version until the `CACHE_NAME` version string inside `sw.js` is bumped manually.
* **Our Solution:** Implemented automated build-content hashing during setup. Each time the container starts, the setup script generates a unique hash based on the codebase files and dynamically updates `sw.js` and `/manifest.json`, forcing client browsers to invalidate their local caches and display updates immediately.

### 4. Splitting Template String Concatenations
* **The Problem:** FastAPI's template engine performs static string replacements on HTML/JS lines containing static prefixes (like `'/static/'` or `'/manifest.json'`), which caused double-prefixing bugs (e.g., `/odysseus/odysseus/static/icon.png`) on subdirectory runs.
* **Our Solution:** Code templates now split paths dynamically in JavaScript (`bp + '/manifest' + '.json'`), bypassing matching regex patterns during template generation while preserving clean client-side resolution.

### 5. Sandboxed Host Filesystem Access
* **The Problem:** Odysseus is run inside a Docker container, isolating it from your host machine's filesystem.
* **Our Solution:** Mapped host volume mounts inside the Docker setup:
  * `/home/ubuntu2` is mapped to `/app/host_home` (Read-Only)
  * `/home/ubuntu2/Files` is mapped to `/app/Files` (Read-Write)
  The agent loop and tool execution modules are updated to recognize these paths, allowing the agent to read and write directly to your host directories when requested.

---

## 📦 OS-Specific Installation Workflows

### 🐋 Method 1: Docker & Compose (Recommended)
This workflow launches the entire Odysseus stack (FastAPI app, ChromaDB vector store, SearXNG search engine, and ntfy server) in a fully isolated container environment.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/adminsir-glich/odysseus.git
   cd odysseus
   ```

2. **Configure your environment:**
   ```bash
   cp .env.example .env
   # Edit .env to set your secrets, API keys, and admin passwords
   ```

3. **Start the containers:**
   ```bash
   docker compose up -d --build
   ```

4. **Verify running containers:**
   ```bash
   docker compose ps
   ```
   Access the app locally at `http://127.0.0.1:7000` or via your reverse proxy subpath.

---

### 🐧 Method 2: Native Linux / macOS
For setups where Docker isn't preferred or when running on macOS to utilize Metal GPU acceleration.

1. **Prerequisites:** Ensure you have Python 3.11+ and `tmux` installed.
2. **Setup virtual environment & install dependencies:**
   ```bash
   git clone https://github.com/adminsir-glich/odysseus.git
   cd odysseus
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Run database migrations & initialization:**
   ```bash
   python setup.py
   ```
4. **Start the application:**
   ```bash
   python -m uvicorn app:app --host 127.0.0.1 --port 7000
   ```

* **For macOS GPU/Metal acceleration:** Use the helper script directly:
  ```bash
  ./start-macos.sh
  ```

---

### 🪟 Method 3: Native Windows
A PowerShell launcher script handles all configuration, virtual environment setups, and dependency installs automatically.

1. **Clone and run the PowerShell launcher:**
   ```powershell
   git clone https://github.com/adminsir-glich/odysseus.git
   cd odysseus
   powershell -ExecutionPolicy Bypass -File .\launch-windows.ps1
   ```
   The setup prints the temporary admin password to the terminal. Open `http://localhost:7000` to log in.

---

## ⚙️ Configuration & Environment Variables

Key deployment variables supported in `.env`:

| Variable | Default | Purpose |
|---|---|---|
| `ODYSSEUS_BASE_PATH` | `/odysseus` | Subpath prefix for reverse-proxy deployments. |
| `LLM_HOST` | `localhost` | Endpoint for local serving runtime (Ollama/vLLM/llama.cpp). |
| `AUTH_ENABLED` | `true` | Gate access behind account logins (Highly Recommended). |
| `SECURE_COOKIES` | `false` | Set to `true` when running behind HTTPS to protect session cookies. |
| `DATABASE_URL` | `sqlite:///./data/app.db` | Path to SQL Database. |
| `CHROMADB_HOST` | `localhost` | Vector store host for persistent agent memory. |
| `PUID` / `PGID` | `1000` / `1000` | Dropped privileges UID/GID for container file ownership correction. |

---

## 🔒 Security Best Practices

Odysseus is a highly capable agent with shell access, file reading, and task scheduling tools.

* **Never Expose Raw Ports:** Keep port `7000`, `8080` (SearXNG), `8100` (ChromaDB), and local model serving ports (`11434`, `8000`) bound to loopback (`127.0.0.1`) or restricted within your private container network. Only expose the authenticated reverse proxy endpoint to the internet.
* **Keep auth enabled:** Do not set `AUTH_ENABLED=false` or `LOCALHOST_BYPASS=true` on public or shared systems.
* **Configure Secure Cookies:** In your `.env` set `SECURE_COOKIES=true` to force browsers to only transmit session tokens over encrypted HTTPS connections.

---

## 🛠️ Contributing

Feel free to open issues or submit pull requests. Bug fixes, mobile CSS styling tweaks, and new tool additions are always welcome.

## 📄 License
Odysseus is open-source software licensed under [AGPL-3.0-or-later](LICENSE).
See [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for full license details of integrated dependencies.
