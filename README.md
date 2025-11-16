# ShovelLauncher

ShovelLauncher — a lightweight, Python‑based Minecraft launcher with dynamic version selection and distributable `.exe` builds.

![ShovelLauncher Logo](shovellauncher/assets/icon.png)

---

## ✨ Features
- 🚀 **Dynamic version picker** — fetches Mojang’s manifest, no hardcoded lists.
- 👤 **Username entry box** — simple onboarding for players.
- 📦 **Parallel downloads** — threaded with retry logic for speed and reliability.
- 🎨 **Custom branding** — polished UI with icon and console styling.
- 🛠️ **Cross‑platform** — runs on Windows, macOS, and Linux (Python source).
- 📂 **Distributable build** — packaged into a single `.exe` via PyInstaller.

---

## 📥 Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/shovellauncher.git
cd shovellauncher
Install dependencies:

bash
pip install -r requirements.txt
Run from source:

bash
python -m shovellauncher
Or download the latest .exe from Releases.

🖥️ Usage
Launch the executable:

bash
ShovelLauncher.exe
Or run from source:

bash
python -m shovellauncher
You’ll see:

Username entry box

Version picker (fetched dynamically)

Progress bar + ETA for downloads

Console output for debug feedback

🛠️ Development
Project structure:

Code
shovellauncher/
 ├── __main__.py        # Entry point
 ├── main.py            # Core launcher logic
 ├── assets/            # Icons, themes
 ├── utils/             # Downloader, logging, config
 ├── ui/                # Frames: UserBox, VersionPicker, Settings
 └── constants.py       # Centralized constants
Build distributable .exe:

bash
python -m PyInstaller --onefile --noconsole --name ShovelLauncher --icon=shovellauncher/assets/icon.ico shovellauncher/__main__.py
🤝 Contributing
Pull requests are welcome! Please keep contributions minimal, modular, and well‑documented. Open issues for bugs, feature requests, or UI/UX improvements.

📜 License
This project is licensed under the MIT License. See LICENSE for details.

🗺️ Roadmap
[ ] Add settings persistence

[ ] Improve UI polish (themes, scaling)

[ ] Add diagnostics module for config/auth testing

[ ] Package builds for macOS/Linux
