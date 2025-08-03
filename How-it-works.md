## ⚙️ How It Works

When you run `MRP`, it:

1. **Loads** the `config.yaml` file.
2. **Validates** the configuration.
3. **Stores** it in an atomic value (for concurrency-safe hot reload).
4. **Watches** `config.yaml` for changes using `fsnotify`.
5. **Updates** the proxy rules dynamically when the file changes.
6. **Starts** an HTTP server on `:8080` and handles incoming requests.

---

## 🖥️ Code Overview (`main.go`)

### 1. `proxyHandler(cfgAtomic *atomic.Value)`

* Reads the current configuration stored in `cfgAtomic`.
* Finds the matching route using `router.FindMatchingRoute`.
* If a match is found:

  * Builds the target URL.
  * Creates a `ReverseProxy` using `httputil.NewSingleHostReverseProxy`.
  * Forwards the request to the target container/port.
* If no route matches, returns a **404**.

---

### 2. `ReloadConfigIfValid(cfgAtomic *atomic.Value)`

* Reloads `config.yaml` from disk.
* Validates it with `config.Validate`.
* Updates the atomic configuration if valid.
* Logs any errors (but does not crash the server).

---

### 3. `main()`

* Loads the initial configuration.
* Sets up `fsnotify` to watch `config.yaml`.
* Prints a CLI banner.
* Starts an HTTP server on `:8080`.

---

## 🔄 Hot Reload Example

When you update `config.yaml`, the watcher automatically reloads it:

```bash
File config.yaml has been updated
Reloaded configuration: 3 routes active
```

No restart is required. 🚀
