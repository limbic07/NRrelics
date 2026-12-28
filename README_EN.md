<div align="center">

<img src="docs/assets/banner.jpg" alt="NRrelics — Elden Ring: Nightreign Relic Automation & Loadout Optimizer" width="100%" />

# NRrelics (NRrelic Bot)

**An automated relic screening, inventory cleanup, save-sync, and exact MILP loadout optimization tool for *Elden Ring: Nightreign***

[![Latest Release](https://img.shields.io/github/v/release/limbic07/NRrelics?style=flat-square&color=D4AF37&label=Release)](https://github.com/limbic07/NRrelics/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/limbic07/NRrelics/total?style=flat-square&color=3B82F6&label=Downloads)](https://github.com/limbic07/NRrelics/releases)
[![GitHub Stars](https://img.shields.io/github/stars/limbic07/NRrelics?style=flat-square&color=F59E0B&label=Stars)](https://github.com/limbic07/NRrelics/stargazers)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#quick-start)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square)](#run-from-source)
[![License](https://img.shields.io/badge/License-GPL--3.0-10B981?style=flat-square)](LICENSE)

[简体中文](README.md) · **English**

[Features](#features) · [Quick Start](#quick-start) · [Scoring & Matching](#rules) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

> [!IMPORTANT]
> **Non-Invasive Design**: NRrelics operates exclusively via local OCR, image recognition, and simulated input. Save synchronization and legality checks perform **strictly read-only in-memory decryption** — it **never modifies game memory, injects into the process, or alters game save files**.
>
> **Language & Display Requirements**:
> - **Game Client Language**: Built-in OCR models and affix dictionaries currently target the **Simplified Chinese** UI of *Elden Ring: Nightreign*.
> - **Aspect Ratio**: Shop Screening and Inventory Cleanup require a **16:9** game viewport (`1920×1080` or `1280×720` Windowed / Borderless recommended; multi-monitor supported).
> - **Brightness**: Set in-game brightness to **5** before running Inventory Cleanup (an experimental *Relative Brightness* toggle is available under Settings if filter boxes are misread).
> - Always **back up your save** via the built-in Save Manager before running bulk Inventory Cleanup.

---

<a id="features"></a>
## ✨ Key Features

| Module | Capabilities |
| :--- | :--- |
| 🛒 **Shop Auto-Screening** | Automates single & 10× relic purchases at the Small Jar Bazaar across **Normal** and **Deepnight** modes (supporting both legacy and new relic pools). Stop by Murk threshold, **stop on Perfect Relic**, or enable **SL Auto-Reload Mode** (automatically reloads your save backup when currency runs low until your target count of qualified relics is obtained). |
| 🧹 **Inventory Auto-Cleanup** | Iterates through the Relic Rites warehouse, distinguishing **Free / Equipped / Favorited / Official** relics. Supports **Sell** and **Favorite** modes, conservative uncertainty protection (never sells on uncertain OCR or unknown status), and **`F10` manual resume** after any safety pause. |
| 🎯 **Presets & Tiered Scoring** | Ships out-of-the-box with **222 built-in build presets** covering all **10 Nightfarers** (separate Normal & Deepnight presets). Supports **Grouped Required Affixes (OR within group, AND across groups)**, per-preset Deepnight blacklist exceptions, and customizable 3-tier positive/negative scoring. |
| 📦 **Inventory & Save Sync** | Directly reads and decrypts PC BND4 saves (**read-only**) to sync every owned relic's color, affixes, and actual ownership of all **118 official relics** into a local SQLite inventory database — without ever writing back to your save file. |
| 🧠 **Exact Loadout Optimizer (MILP)** | Powered by **SciPy HiGHS Mixed-Integer Linear Programming** for mathematically proven optimal loadouts across **10 Nightfarers × 74 Vessels**. Supports **Normal** & **Deep Optimization** (isolated worker search up to 5,000 sets with damage/survivability metrics, baseline diffing, 2–4 loadout side-by-side comparison, equivalent swaps, and strict-dominance pruning), positive AND/OR requirement groups, **negative/exclusion constraints**, accurate stackable affix tables, and **left-to-right override rules** for starting Ash of War, Sorcery, Incantation, and weapon-pool affixes. |
| 💾 **Save Manager & Rule Validation** | Auto-detects Steam installations across drives, supports multi-slot backup & safe restore (atomic temp-file swap + `.bak` preservation), and provides read-only **per-character Relic Rule Validation** on `.sl2` / `.co2` saves (current saves, backups, or external files, with optional **ID Consistency** verification). |

### End-to-End Workflow

```mermaid
flowchart LR
    A["1. Save Manager · One-Click Backup"] --> B["2. Shop & Warehouse · OCR + 222 Presets"]
    B --> C["3. Inventory · Read-Only BND4 Sync"]
    C --> D["4. MILP Optimizer · Proven Optimal & Deep Search"]
    A -.-> E["Rule Validation · Read-Only Legality & ID Check"]
```

---

<a id="quick-start"></a>
## 🚀 Quick Start

### Pre-Built Release (Recommended for Players)

1. Download the latest Windows x64 archive (e.g. `NRrelics-v3.1.2-windows-x64.zip`) from [**GitHub Releases**](https://github.com/limbic07/NRrelics/releases/latest).
2. Extract to a regular local folder and launch `NRrelic_Bot.exe` (run as **Administrator** if inputs do not register inside the game).
3. **222 build presets** and local OCR models are bundled — ready to use immediately.
4. Use global hotkeys **`F10`** (Start / Resume cleanup) and **`F11`** (Stop safely).

<a id="run-from-source"></a>
<details>
<summary>💻 <b>Run from Source / Build (Developers)</b></summary>

```bash
git clone https://github.com/limbic07/NRrelics.git
cd NRrelics

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

python main.py
```

Run tests:
```bash
pip install pytest
pytest
```

Package standalone executable:
```bash
pip install pyinstaller
pyinstaller NRrelic_Bot.spec
```

</details>

---

<a id="rules"></a>
## 🎯 Matching & Scoring Rules

- **Qualification**: Evaluated independently per active dedicated preset (`Active General Preset ∪ Dedicated Preset`). A relic passes if it satisfies at least one active preset's required groups (**OR within each group, AND across groups**), reaches the **2-affix** or **3-affix** threshold, and avoids active blacklist penalties.
- **Optional Composite Scoring** (configurable under *Settings → Composite Scoring*):
  - **Positive tiers**: Core (`+10`) / Secondary (`+6`) / Bonus (`+2`) — unwanted positive affixes can also be assigned negative tiers.
  - **Negative tiers**: Unacceptable (`-12`) / Harmful (`-4`) / Negligible (`0`).
  - **Thresholds**: Default Keep line `16`, Backup line `10` (both shop and warehouse preserve relics meeting the Backup line or above; all scores & thresholds are customizable).
- **Perfect Relics & History**: Dedicated matches with ≥3 valid affixes and zero OCR uncertainty are tagged as Perfect Relics (with an optional *Stop on Perfect Relic* switch in Shop Screening). All qualified relics are appended immediately to `data/relic_history.jsonl`.

---

<a id="faq"></a>
## ❓ FAQ & Troubleshooting

<details>
<summary><b>OCR fails to initialize on launch</b></summary>

Install the [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe) and restart the application.

</details>

<details>
<summary><b>The script runs, but nothing happens in-game</b></summary>

Run `NRrelic_Bot.exe` **as Administrator** and ensure the game window stays focused in the foreground.

</details>

<details>
<summary><b>Warehouse cleanup fails to enter or pauses mid-run</b></summary>

Set in-game brightness to **5**. If filter boxes are still misread due to display gamma/HDR, enable **Experimental: Relative Brightness** under *Settings → Developer Settings*. On `v3.1.1+`, you can verify cursor position and press **`F10`** in-game to manually resume after a safety pause.

</details>

<details>
<summary><b>Where is user data stored?</b></summary>

All settings, custom presets, SQLite inventory, history logs, and save backups are stored locally inside the `data/` folder alongside the executable.

</details>

---

## 🛠️ Tech Stack

- **GUI**: PySide6 + PySide6-Fluent-Widgets (Light & Dark themes)
- **OCR**: RapidOCR (`LineOnlyRapidOCR` single-line inference with `PP-OCRv6_rec_small.onnx`) + RapidFuzz
- **Vision & Automation**: OpenCV + Pillow + PyDirectInput / PyAutoGUI / pywin32
- **Optimization**: SciPy (`scipy.optimize.milp` / HiGHS) + NumPy
- **Save Parsing**: `cryptography` (read-only in-memory PC BND4 decryption)

---

## 📚 Documentation

> Note: Detailed technical docs below are written in Chinese.

- [Deep Optimization & Loadout Comparison](docs/DEEP_OPTIMIZATION_3_1.md)
- [Save Relic Validation Rules](docs/save_validation_rules.md)
- [Matching & Safety Behavior](docs/relic-matching.md)
- [Grouped Required Affixes Guide](docs/grouped-requirements.md)
- [Affix Catalog Provenance](docs/affix-catalog-provenance.md)
- [OCR Diagnostics & Data Collection](docs/ocr-data-collection.md)
- [Changelog](CHANGELOG.md) · [Contributing Guide](CONTRIBUTING.md)

---

## 🙏 Credits, License & Disclaimer

- Affix parameter metadata draws on [ip1259/Elden-Ring-Nightreign-Legal-Relic-Generator](https://github.com/ip1259/Elden-Ring-Nightreign-Legal-Relic-Generator) (GPLv3, retained in `docs/third-party/affix-parameters/LICENSE`) and [slavone/nighreign_relic_calculator](https://github.com/slavone/nighreign_relic_calculator).
- Read-only save decryption and validation reference tables draw on [alfizari/Elden-Ring-Nightreign-Save-Editor](https://github.com/alfizari/Elden-Ring-Nightreign-Save-Editor) (MIT license, retained in `data/relic_validation/LICENSE-MIT.txt`) and community PR #9.
- Released under the [**GNU General Public License v3.0 (GPL-3.0)**](LICENSE).

> [!WARNING]
> This project is intended strictly for educational and personal utility purposes. While it does not modify game files, memory, or saves, automated input tools may still carry terms-of-service risks. Use at your own discretion and responsibility.
