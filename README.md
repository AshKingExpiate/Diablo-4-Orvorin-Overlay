# Diablo‑4‑Orvorin‑Overlay

**Author:** AshKingExpiate

A lightweight overlay for *Diablo 4* that delivers real‑time information, UI tweaks, and quality‑of‑life improvements while you play.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The **Diablo‑4‑Orvorin‑Overlay** runs alongside the game and draws additional data directly on the screen. It is fully open‑source, written in C#, and works on Windows 10/11. The overlay is designed to be unobtrusive, highly customizable, and easy to set up.

---

## Features

- **Live stats** – health, mana, cooldown timers, and resource counters.
- **Customizable UI** – change position, size, font, and colors of each element.
- **Map & waypoint assistance** – quick view of nearby objectives.
- **Performance‑friendly** – minimal impact on frame rate.
- **Hot‑key support** – toggle visibility, lock position, and more.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `OrvorinOverlay.exe` as administrator (required for screen drawing).

> **Note:** The overlay must be started **after** launching *Diablo 4*.

---

### Common settings

| Setting | Description | Example |
|---------|-------------|---------|
| `opacity` | Overall transparency (0‑1). | `0.85` |
| `scale` | UI scaling factor. | `1.2` |
| `hotkeys.toggleOverlay` | Key to show/hide the overlay. | `"F12"` |
| `elements.health.enabled` | Show health bar? | `true` |
| `elements.mana.position` | X/Y coordinates for mana counter. | `{ "x": 150, "y": 30 }` |

Edit the file with any text editor, save, and restart the overlay to apply changes.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

Please follow the existing code style and include tests for new functionality when applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

Enjoy a smoother *Diablo 4* experience with the Orvorin overlay!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```