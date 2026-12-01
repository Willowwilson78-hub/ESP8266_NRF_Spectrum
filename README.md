<div align="center">

# 📡 Hoshino-Dev NRF Spectrum

**A pocket 2.4GHz spectrum analyzer built on an ESP8266, an nRF24L01+, and a 1.8" color TFT.**

No app, no cloud — just a battery, a screen, and a live view of the 2.4GHz band.

![Platform](https://img.shields.io/badge/platform-ESP8266-blue?logo=espressif&logoColor=white)
![Board](https://img.shields.io/badge/board-NodeMCU%20%2F%20D1%20mini-informational)
![Display](https://img.shields.io/badge/display-ST7735%20128%C3%97160-success)
![Radio](https://img.shields.io/badge/radio-nRF24L01%2B-orange)
![Firmware](https://img.shields.io/badge/firmware-Arduino%20%7C%20PlatformIO-orange)
![License](https://img.shields.io/badge/license-Apache%202.0-brightgreen)

[▶️ Watch the demo](#) · [⚡ Quick Start](#-quick-start) · [🎛️ Controls](#-controls) · [🩺 Troubleshooting](#-troubleshooting)
</div>

<!-- IMAGE: hero shot of the finished device, screen on, spectrum trace visible -->
![Hoshino-Dev NRF Spectrum in action](IMAGE_HERO)

---

## ✨ Overview

This project turns an **ESP8266** (NodeMCU or Wemos D1 mini), an **nRF24L01+** radio module, and a **1.8" ST7735 TFT (128×160)** into a handheld 2.4GHz spectrum analyzer.

The nRF24 doesn't demodulate anything — it sweeps its 126 channels and reports whether each one is busy (RPD, "received power detect"). The firmware turns that sweep into a live spectrum trace with peak-hold, a scrolling waterfall history, and a frequency ruler, redrawn directly on the TFT with no PC required.

|  | What it does |
| :--- | :--- |
| **Scan** | Sweeps 2.400–2.525 GHz (or a filtered Wi-Fi / Bluetooth / BLE / RC-drone subset) channel by channel |
| **Display** | Live spectrum bars + peak-hold dots + a heat-mapped waterfall history |
| **Boot** | Plays a custom animated GIF from the filesystem on power-up |
| **Battery** | Reads pack voltage on an ADC pin and shows an icon + percentage |
| **Themes** | 15 built-in color themes, cycled with a button press, saved to flash |

---

## 📑 Table of Contents

| | |
| :--- | :--- |
| [✨ Overview](#-overview) | [🛠️ Installation](#-installation) |
| [⚡ Quick Start](#-quick-start) | [🔌 Wiring](#-wiring) |
| [🧠 How It Works](#-how-it-works) | [🎛️ Controls](#-controls) |
| [🧰 Hardware Requirements](#-hardware-requirements) | [🔋 Battery Monitoring](#-battery-monitoring) |
| [🎨 Customizing the Boot Animation](#-customizing-the-boot-animation) | [🩺 Troubleshooting](#-troubleshooting) |
| [❓ FAQ](#-faq) | [🤝 Contributing](#-contributing) |

---

## ⚡ Quick Start

1. **Wire it up** — see [Wiring](#-wiring) below.
2. **Flash the firmware** — open the project in VS Code with PlatformIO, then *Build & Upload* ([details](#-installation)).
3. **(Optional) Add a boot animation** — drop a `boot.gif` onto the filesystem image ([details](#-customizing-the-boot-animation)).
4. **Power it up** — hold the BOOT button briefly to pause the scan, hold longer to resume.

---

## 🧠 How It Works

```text
            nRF24L01+  (126 channels, 1 MHz apart)
                 │
                 │  channel hop + RPD read, ~128µs dwell per channel
                 ▼
          channelLevel[] / channelPeak[]   (running average + peak-hold)
                 │
                 │  resample to screen width
                 ▼
            envelope[] / peakEnvelope[]
                 │
                 ├──► live trace + peak dots  ──►  TFT_eSPI  ──►  ST7735
                 └──► waterfall row  ──────────►  heat palette  ──►  ST7735
```

Each sweep takes roughly `126 channels × ~130µs`, so the display refreshes fast enough to feel live, while a slower-moving peak-hold trace makes brief bursts (like a Wi-Fi beacon) easy to spot even between redraws.

<!-- IMAGE: close-up of the live spectrum screen, waterfall visible underneath -->
![Spectrum + waterfall screen](IMAGE_SCREEN_SPECTRUM)

---

## 🧰 Hardware Requirements

| Item | Detail |
| :--- | :--- |
| **Board** | ESP8266 — NodeMCU v2/v3 or Wemos D1 mini |
| **Radio** | nRF24L01+ (2.4GHz, SPI) |
| **Display** | ST7735 TFT, 128×160, SPI |
| **Power** | Single-cell Li-ion + 5V boost converter, or USB |
| **Controls** | One pushbutton on the BOOT/FLASH pin (**GPIO0**) |
| **Storage** | Onboard flash, formatted **LittleFS** (for the boot GIF and saved settings) |
| **Software** | PlatformIO (VS Code extension) |

---

## 🔌 Wiring

| Function | Pin | GPIO | Notes |
| :--- | :---: | :---: | :--- |
| nRF24 CE | D1 | 5 | |
| nRF24 CSN | D2 | 4 | |
| nRF24 SCK | D5 | 14 | shared with TFT SCL |
| nRF24 MOSI | D7 | 13 | shared with TFT SDA |
| nRF24 MISO | D6 | 12 | |
| TFT CS | D0 | 16 | |
| TFT DC | D8 | 15 | |
| TFT SCL | D5 | 14 | shared with nRF24 SCK |
| TFT SDA | D7 | 13 | shared with nRF24 MOSI |
| TFT RST | — | — | tie to 3V3 (unused in software) |
| TFT BLK (backlight) | — | — | tie to 3V3, or drive with PWM — see firmware |
| Button (pause / theme) | D3 | 0 | button to GND, internal pull-up |
| Status LED | D4 | 2 | onboard LED, optional |
| Battery sense | A0 | — | see [Battery Monitoring](#-battery-monitoring) |

<!-- IMAGE: wiring diagram or breadboard/PCB photo with labeled connections -->
![Wiring overview](IMAGE_WIRING)

> ⚠️ Put a **10µF + 100nF** decoupling pair right at the nRF24's VCC/GND pins. Without it, the radio's sweep current can sag the 3.3V rail enough to make the scan look weak or noisy.

---

## 🛠️ Installation

| Step | Action |
| :---: | :--- |
| 1 | Clone or download this repository. |
| 2 | Open the project folder in **Visual Studio Code** with the PlatformIO extension installed. |
| 3 | PlatformIO automatically fetches the dependencies (`RF24`, `TFT_eSPI`, `AnimatedGIF`, `ArduinoJson`) and the pin configuration from `platformio.ini`. |
| 4 | If you're on a **Wemos D1 mini** instead of a NodeMCU, change `board = nodemcuv2` to `board = d1_mini` in `platformio.ini`. |
| 5 | Connect the board over USB, then **Build** and **Upload**. |
| 6 | **Upload Filesystem Image** (PlatformIO → *Platform* → *Upload Filesystem Image*) to send `boot.gif` and other data files to flash. |

### One-click flashing (Windows)

`flash_all.bat`, included in this repo, runs all three PlatformIO steps — build, upload firmware, upload filesystem — in one go, using PlatformIO's own `esptool` wrapper under the hood so the correct flash offsets are always used.

```bat
flash_all.bat                        :: default env, auto-detect COM port
flash_all.bat d1_mini                :: use a different PlatformIO environment
flash_all.bat nodemcuv2 COM5          :: pin down the environment and COM port
flash_all.bat nodemcuv2 COM5 erase    :: full-chip erase before flashing
```

Requires PlatformIO Core on your PATH (`pip install -U platformio`), or run it from VS Code's *PlatformIO Core CLI* terminal.

---

## 🎛️ Controls

| Input | Action |
| :--- | :--- |
| **Button — quick press** | Cycle to the next color theme (saved automatically after ~0.6s) |
| **Button — hold ~0.6s** | Pause / resume scanning |

<!-- IMAGE: theme cycling, a few screenshots side by side showing different color themes -->
![Available color themes](IMAGE_THEMES)

---

## 🔋 Battery Monitoring

The firmware reads pack voltage through a resistor divider into **A0** and converts it to a percentage using a Li-ion discharge curve (4.2V ≈ full, 3.2V ≈ empty). The icon turns red under 15%.

- Works with the onboard divider already present on A0 (NodeMCU/D1 mini), plus **one external resistor** from the battery's positive terminal.
- The reading is an estimate: under load, voltage sags below the resting value, so the percentage will read a little low while the radio is actively scanning.
- A calibration constant (`BAT_CAL`) is provided in the firmware to correct for resistor tolerance — compare the displayed voltage against a multimeter once and adjust.

<!-- IMAGE: battery indicator close-up, top-right corner of the screen -->
![Battery indicator](IMAGE_BATTERY)

---

## 🎨 Customizing the Boot Animation

Drop a `boot.gif` into the `data/` folder before running **Upload Filesystem Image**. A few notes:

- Keep it small — this is an ESP8266, not a phone. 128×160 or smaller, a modest color count, and a short loop all help.
- If playback looks broken or "shattered," the GIF is likely using frame-disposal optimizations the decoder doesn't expect; re-export it with `gifsicle -U` to unoptimize it first.
- A `profile.json` file alongside it can set the default theme colors shown during boot.

<!-- IMAGE: boot animation frame(s) / gif preview -->
![Boot animation preview](IMAGE_BOOT_GIF)

---

## 🩺 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| Colorful noise along the top/left edge of the screen | The ST7735's full RAM window isn't being cleared; make sure you're on the latest firmware (fixed by clearing the true 132×162 RAM window, not just the visible area). |
| Boot GIF looks "shattered" or glitchy | Re-export with `gifsicle -U --colors 64 boot.gif -o boot.gif` to unoptimize transparent-frame GIFs. |
| Spectrum bars look low even with strong signals | Check `sensitivity` (noise floor, don't raise it to compensate) and consider raising the display gain or per-channel dwell time. |
| Weak-looking scan, especially on battery | Add the 10µF + 100nF decoupling pair at the nRF24, and confirm the 3.3V rail isn't sagging under load. |
| Battery percentage is off | Set `BATTERY_SHOW_VOLTS = true`, compare against a multimeter at the battery terminals, and set `BAT_CAL` accordingly. |
| Won't flash / stuck in a boot loop | Don't hold the pause/theme button during power-up or reset — it shares the BOOT pin (GPIO0). |

---

## ❓ FAQ

**Can it decode Wi-Fi or Bluetooth packets?**
No. The nRF24 only reports channel occupancy (RPD), not packet contents — this is an energy/activity scanner, not a sniffer.

**Why nRF24 instead of a dedicated RF chip?**
Cost and availability. It can't match a real spectrum analyzer, but it's enough to spot busy channels, nearby transmitters, and interference sources for a few dollars.

**Does it need Wi-Fi?**
No — the firmware disables the ESP8266's Wi-Fi radio on boot to save power and keep the ADC reading clean.

**Can I run it without a battery, on USB only?**
Yes. Battery monitoring will just show `--` if nothing is connected to the sense pin.

---

## 🤝 Contributing

Issues and pull requests are welcome. If you report a problem, please include your board (NodeMCU vs. D1 mini), wiring, and what the screen shows — it makes debugging much faster.

Hardware design files (Gerber / EasyEDA) are published alongside the firmware so anyone can build or modify their own board.

---

## 📄 License

Released under the **Apache License 2.0** — see the `LICENSE` file for details.

<div align="center">

---

**If this project was useful to you, consider giving it a ⭐.**

Made with ❤️ by Hoshino-Dev.

</div>
