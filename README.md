# ⏰ Digital Clock

A sleek, minimalist digital clock built with **PyQt6** that displays the current time in a glowing green, seven-segment-style font against a pitch-black background.

---

## ✨ Features

- 🕒 **Real-time updates** — Refreshes every second via `QTimer`
- 🎨 **Custom font support** — Loads the classic `DS-DIGIT.ttf` seven-segment display font
- 💚 **Retro terminal aesthetic** — Bright green (`hsl(111, 100%, 50%)`) digits on a black background
- 🖥️ **Clean, frameless-feeling layout** — Centered time display with a simple vertical box layout
- ⚡ **Lightweight** — Minimal dependencies, single-file implementation

---

## 📸 Preview

> A black window displaying bright green digital-style digits, e.g. `03:45:12 PM`

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+**
- **PyQt6**

### Installation

```bash
# Install PyQt6
pip install PyQt6
```

### Required Assets

Place the following files in the **same directory** as the script:

| File | Purpose |
|------|---------|
| `DS-DIGIT.ttf` | Seven-segment style font for the clock digits |
| `clock.png` | Window icon |

> 💡 If you don't have `DS-DIGIT.ttf`, you can download it from [DaFont](https://www.dafont.com/ds-digital.font). The app will fall back to a default system font if the file is missing.

### Run

```bash
python digital_clock.py
```

---

## 🧠 How It Works

1. **`DigitalClock` class** — Subclasses `QWidget` to create the clock window.
2. **`initUI()`** — Builds the UI:
   - Sets window title, size, and icon
   - Loads the custom font with `QFontDatabase`
   - Styles the label with a 150px green font and black background
   - Starts a `QTimer` that fires every 1000ms
3. **`update_time()`** — Called every second to fetch `QTime.currentTime()` and format it as `hh:mm:ss AP` (12-hour format with AM/PM).

---

## 🎛️ Customization Tips

| What to change | Where | Example |
|----------------|-------|---------|
| **Clock color** | `setStyleSheet` | `color: hsl(111, 100%, 50%)` → `color: cyan` |
| **Font size** | `QFont(font_family, 150)` | Change `150` to `100` |
| **12h vs 24h format** | `toString("hh:mm:ss AP")` | Remove `AP` for 24-hour format |
| **Window size** | `setGeometry(400, 250, 300, 100)` | Adjust width/height |
| **Update interval** | `self.timer.start(1000)` | `500` for half-second updates |

---

## 🗂️ Project Structure

```
digital-clock/
├── digital_clock.py     # Main application
├── DS-DIGIT.ttf         # Custom seven-segment font
├── clock.png            # Window icon
└── README.md            # This file
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| `IndexError` on `applicationFontFamilies(font_id)[0]` | Ensure `DS-DIGIT.ttf` exists in the script directory |
| Clock face not visible | Make sure the window isn't hidden behind other windows |
| Missing icon | Verify `clock.png` is present (app still works without it) |

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

## 🙌 Acknowledgments

- [PyQt6](https://pypi.org/project/PyQt6/) — The Qt toolkit for Python
- [DS-Digital Font](https://www.dafont.com/ds-digital.font) — Seven-segment display typography

---

<p align="center">
  <b>Enjoy the glow of time ticking by. ⏳</b>
</p>