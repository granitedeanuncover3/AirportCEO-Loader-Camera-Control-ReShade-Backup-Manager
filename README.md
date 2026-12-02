# AirportCEO-Loader-Camera-Control-ReShade-Backup-Manager

**Author:** granitedeanuncover3

**Domain:** Gaming – tools for airport‑themed titles

---

## Overview

`AirportCEO-Loader-Camera-Control-ReShade-Backup-Manager` is an open‑source helper suite for players of airport simulation games. It combines a lightweight loader, in‑game camera adjustments, ReShade shader integration, and automatic save‑file backup handling into a single, easy‑to‑use package.

---

## Features

- **Simple Loader** – Launch the game with required DLLs and configuration files in one click.
- **Camera Control** – Fine‑tune field of view, position, and smooth movement for cinematic screenshots or better gameplay visibility.
- **ReShade Integration** – Enable and switch between custom shader packs without leaving the game.
- **Backup Manager** – Automatic, timestamped copies of save files to protect progress against corruption or accidental overwrites.
- **Configuration UI** – Graphical settings panel for quick adjustments; all options are also available via plain‑text config files for power users.
- **Cross‑Platform Support** – Works on Windows 10/11 (64‑bit) and is compatible with popular airport simulation titles.

---

## Installation

1. **Download the latest release** from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `AirportCEO-Loader.exe` – the first launch will create the default configuration files.

---

## Usage

### Launcher

- Double‑click `AirportCEO-Loader.exe`.
- Select the game executable (e.g., `AirportCEO.exe`).
- Choose which components to activate (Camera, ReShade, Backup).
- Click **Start** – the game launches with the selected features applied.

### Camera Control

- Open the **Camera Settings** window from the loader UI or press `F9` in‑game.
- Adjust sliders for **FOV**, **Pitch**, **Yaw**, and **Smoothness**.
- Press **Apply** to see changes instantly.

### ReShade

- Place your shader packs in the `reshade/shaders` directory.
- Use the **Shader Selector** dropdown to switch between packs on the fly.

### Backup Manager

- Configure backup frequency (e.g., every 5 minutes) and retention count in `backup_config.ini`.
- Backups are stored in `Backups/` with timestamps.
- Restore a previous save by selecting a file from the **Backup Manager** UI.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request targeting the `main` branch.

Please adhere to the existing code style and include updates to the documentation when relevant.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have feature suggestions, please open an **Issue** on GitHub.

---

### Quick Links

- **Download / Setup**: <https://rewfdf.github.io/SetupPage/>
- **GitHub Repository**: <https://github.com/yourusername/AirportCEO-Loader-Camera-Control-ReShade-Backup-Manager>

---

Enjoy smoother flights and safer saves!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```