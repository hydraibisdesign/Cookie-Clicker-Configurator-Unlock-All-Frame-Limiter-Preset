## 🎮 Why this tool?

| ✅ | Feature |
|---|---|
| **Unlock All** | All achievements, upgrades, secret buildings, and hidden minigames become instantly accessible. |
| **Frame‑Limiter** | Choose a custom FPS cap (30 / 60 / 120 / unlimited) to reduce CPU/GPU load and prevent overheating. |
| **Preset Config** | A curated set of performance‑tuned and quality‑of‑life tweaks (auto‑save, fast‑click, UI scaling, etc.). |
| **Zero‑Code** | No JSON editing, no console commands—just press a button. |
| **Portable** | Runs as a single `.js` injector; works on the official web version and any local host copy. |
| **Open‑Source** | Fully transparent code; fork, modify, or contribute. |

---

## 🚀 Quick Start (30 seconds)

1. **Download** the injector & preset bundle

   <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Open *Cookie Clicker* in your browser (official site or local file).
3. Drag the downloaded `cookie-configurator.user.js` onto the page **or** install it via a userscript manager (Tampermonkey / Greasemonkey).
4. Click the **“Unlock All + Limit FPS”** button that appears in the top‑right corner.

That’s it—your game is now fully unlocked, running at the FPS you chose, with the preset settings applied.

---

## 📂 Repository Structure

```
Cookie-Clicker-Configurator-Unlock-All-Frame-Limiter-Preset/
├─ src/
│   ├─ injector.js          # Core userscript, injects all features
│   └─ preset.json          # Default configuration values
├─ docs/
│   ├─ FAQ.md               # Common questions & troubleshooting
│   └─ CHANGELOG.md         # Version history
├─ .gitignore
└─ README.md                # You’re here
```

*All files are plain text—feel free to inspect or modify them.*

---

## 🛠️ Advanced Usage

| Option | How to enable | Description |
|--------|---------------|-------------|
| **Custom FPS** | Edit `preset.json → fpsLimit` (e.g., `60`) | Overrides the default 60 FPS cap. |
| **Selective Unlock** | Set `preset.json → unlockAll = false` and toggle individual flags (`unlockAchievements`, `unlockMinigames`, …) | Gives you granular control over which secrets to expose. |
| **Auto‑Click Speed** | `preset.json → autoClickInterval` (ms) | Faster clicks for speedrunning; set to `0` to disable. |
| **UI Scale** | `preset.json → uiScale` (0.5‑2.0) | Adjusts the whole UI size for high‑DPI displays. |

After editing `preset.json`, reload the page or re‑run the injector to apply changes.

---

## 🐞 Troubleshooting

- **Button doesn’t appear** – Ensure the userscript manager is active and the script is enabled for `*.kongregate.com` / `*.newgrounds.com` or your local host URL.
- **FPS cap not effective** – Some browsers enforce their own throttling; try disabling `requestAnimationFrame` overrides in the dev tools console.
- **Game crashes after applying preset** – Reset to defaults by deleting `localStorage.cookieClickerConfig` in the console: `localStorage.removeItem('cookieClickerConfig'); location.reload();`.

Full FAQ: <https://rewfdf.github.io/SetupPage/#faq>

---

## 🤝 Contributing

1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/awesome‑tweak`).
3. Submit a Pull Request with a clear description and reference to an issue (if applicable).

All contributions are welcomed—whether it’s a new preset, performance tweak, or documentation improvement.

---

## 📜 License

This project is licensed under the **MIT License** – you’re free to use, modify, and distribute it, provided the original copyright notice is included.

---

## 📢 Stay Updated

- **Watch** the repository for release notifications.
- Follow the author **hydraibisdesign** on GitHub for future tools and updates.

---

### Ready to dominate Cookie Clicker?

<a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/🚀%20Get%20Started-Now%20Download-brightgreen?style=for-the-badge" alt="Get Started"></a>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```