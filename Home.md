## 🌀 Stargate — Modern Reverse Proxy written in Go

**Stargate** is a lightweight, hot-reloadable reverse proxy built in Go.
It is designed for **containerized environments**, enabling traffic routing based on dynamic rules defined in a YAML configuration file.

---

### ✨ Features

* 🧠 **Hot reload** when `config.yaml` is updated
* 🚀 **Blazing fast** thanks to Go’s native HTTP server
* 🧩 **Modular routing** via a clean `router` package
* 🧾 **Simple YAML configuration** (host + path matching + destination)
* 🛠️ Minimal setup, ideal for development or local container routing

---

### 📦 Configuration

Stargate uses a `config.yaml` file that defines routing rules.
Each route has a `match` section (host/path) and a `forwardTo` destination.

```yaml
routes:
  - match:
      host: example.com
      path: /api
    forwardTo:
      container: my-api-service
      port: 3000
```

---

### 🧪 Hot Reload

Stargate watches `config.yaml` using [`[fsnotify](https://github.com/fsnotify/fsnotify)`](https://github.com/fsnotify/fsnotify) and reloads the routing config at runtime—no restart needed.

---

### ▶️ Getting Started

```bash
git clone https://github.com/votre-user/stargate.git
cd stargate
go run main.go
```

Make sure `config.yaml` exists at the root. Then visit `http://localhost:8080`.

---

### 📁 Project Structure

```
stargate/
├── config/       # YAML loader & validation
├── router/       # Route matching logic
├── static/       # Static files (optional)
├── cmd/          # CLI entry point (if needed)
├── web/          # (Reserved for future dashboard UI)
├── config.yaml   # Your routing configuration
├── Dockerfile    # Container support
├── [LICENSE](https://chatgpt.com/blob/main/LICENSE)
└── main.go       # App entry
```

---

### 📝 License

MIT — see [LICENSE](../blob/main/LICENSE) for details.
