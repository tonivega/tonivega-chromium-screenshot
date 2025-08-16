# 📸 Toni Vega Go Portable Webpage to PNG Renderer

A **self-contained Go program** that:
- Accepts a URL and viewport size as arguments
- Bundles Chromium internally (no system install required)
- Captures the webpage as a PNG
- Outputs PNG to **stdout** (perfect for piping or redirection)
- Sends logs and debug info to **stderr**
- Works completely offline — one binary, zero dependencies

---

## ✨ Features
- **Portable** — Chromium is embedded into the binary, works even on fresh systems
- **Viewport control** with `WIDTHxHEIGHT` syntax
- **Stdout PNG output** for scripting & pipelines
---

## 🚀 Usage

```bash
./screenshot -url https://example.com -viewport 1920x1080 > output.png
```

* `-url` **(required)** — The webpage to capture.
* `-viewport` — Viewport in `WIDTHxHEIGHT` format. Default: `1280x720`.
* `-timeout` — Maximum load time in seconds. Default: `15`.

### Example:

```bash
./screenshot -url https://news.ycombinator.com -viewport 1366x768 > hn.png
```

---

## ⚙️ Output & Logging

* **PNG image** → `stdout`
  Redirect to a file:

  ```bash
  ./screenshot -url https://example.com > page.png
  ```
* **Logs & debug info** → `stderr`
  Useful for verbose logging without corrupting binary output.

---

## 🛠 Build for Other Platforms


Ask me if you need arm64, windows or mac.


---

## 📄 License

Private

---

## 💡 Tips

* You can pipe directly into image viewers:

  ```bash
  ./screenshot -url https://example.com | feh -
  ```
* Perfect for **CI pipelines** to capture visual test evidence.
* No WebDriver, no Selenium, no system Chrome — **truly standalone**.


