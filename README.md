# 🚗 Driver Drowsiness Detection System

> Real-time, edge-deployable drowsiness detection — webcam in, buzzer alarm + Telegram emergency alert out. No GPU. No cloud.

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-orange?style=flat-square)
![ESP32](https://img.shields.io/badge/ESP32-Arduino-red?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## 📌 Problem Statement

Drowsy driving kills silently. The driver is almost always the last to notice — and most affordable vehicles have zero active safeguard. This project is a low-cost, hardware-integrated answer to that gap, built entirely from scratch using a standard webcam and an ESP32 microcontroller.

---

## 🧠 How It Works

**MediaPipe Face Mesh** maps 468 facial landmarks per frame. Six points around each eye calculate the **Eye Aspect Ratio (EAR)** — a ratio that stays ~0.3 when eyes are open and drops toward 0 on closure.

| State | Condition | Action |
|-------|-----------|--------|
| 🟢 SAFE | Eyes open (EAR > 0.23) | Buzzer off, LCD resets |
| 🟡 WARNING | Counter > 20 frames | LED blinks + 3 slow beeps |
| 🔴 ALERT | Counter > 40 frames | LCD flashes + 20 rapid beeps |
| 👤 HEAD DOWN | No face detected | Counter resets, no false escalation |

> Threshold tuned to **0.23** to catch micro-closures early.

---

## ⚙️ System Pipeline

```
Webcam → OpenCV → MediaPipe → EAR Calculation → State Machine
    → PySerial (9600 baud) → ESP32 → Buzzer + LED + I2C LCD + Telegram Bot
```

---

## 🔩 Hardware Response

- **WARNING** → LED blinks + 3 slow beeps
- **ALERT** → LCD flashes + 20 rapid beeps *(acoustically distinct — driver can identify by sound alone)*
- **SAFE** → Buzzer cuts off instantly, LCD resets
- **Telegram WARNING** → Fires after 3rd drowsy event within 5 minutes
- **Telegram ALERT** → Fires immediately with 30-second cooldown to prevent spam
- **WiFi watchdog** → Auto-reconnects every 10 seconds
- **Offline fallback** → Hardware alerts still function if WiFi fails at boot
- **ESP32 independence** → Holds state even if Python crashes

---

## 🔧 Tech Stack

| Layer | Technology |
|-------|-----------|
| Vision | Python, OpenCV, MediaPipe Face Mesh |
| Math | NumPy (EAR calculation) |
| Serial | PySerial |
| Microcontroller | ESP32 (Arduino IDE) |
| Display | I2C LCD 16×2 |
| Alert Hardware | Active Buzzer, LED |
| Notifications | Telegram Bot API |

---

## 📁 Project Structure

```
Driver-drowsiness-detection/
├── Python/
│   ├── jayanope.py          ← Main detection script
│   └── requirements.txt     ← Python dependencies
└── ESP32/
    └── jayanope/
        └── jayanope.ino     ← ESP32 firmware (Arduino sketch)
```

---

## 🚀 Setup & Installation

### Prerequisites
- Python 3.8+
- Arduino IDE (for flashing ESP32)
- A webcam
- ESP32 board with buzzer, LED, I2C LCD wired up

### Python Side

```bash
# Clone the repository
git clone https://github.com/Hemanadhan0306/Driver-drowsiness-detection.git
cd Driver-drowsiness-detection

# Install dependencies
pip install -r Python/requirements.txt

# Run the detection script
python Python/jayanope.py
```

### ESP32 Side

1. Open `ESP32/jayanope/jayanope.ino` in Arduino IDE
2. Install required libraries: `LiquidCrystal_I2C`, `UniversalTelegramBot`, `WiFi`
3. Update your **WiFi credentials** and **Telegram Bot Token** in the sketch
4. Flash to your ESP32 board

### Telegram Bot Setup

1. Create a bot via [@BotFather](https://t.me/BotFather) on Telegram
2. Copy the bot token into the ESP32 sketch
3. Add your chat ID for alert delivery

---

## 📊 EAR Algorithm

The **Eye Aspect Ratio** is calculated as:

```
EAR = (|p2 - p6| + |p3 - p5|) / (2 × |p1 - p4|)
```

Where `p1–p6` are the six eye landmark coordinates from MediaPipe Face Mesh.

- EAR ≈ **0.3** → eyes open
- EAR → **0** → eyes closed
- Threshold set at **0.23** for early micro-closure detection

---

## 🔌 Circuit Overview

| Component | ESP32 Pin |
|-----------|-----------|
| Active Buzzer | GPIO 26 |
| LED | GPIO 27 |
| I2C LCD (SDA) | GPIO 21 |
| I2C LCD (SCL) | GPIO 22 |

> Full circuit diagram coming soon.

---

## 👥 Team

Built at **Puducherry Technological University**

- [Sharan G](https://www.linkedin.com/in/sharan-g-0604b6279/)
- [HemaNadhan V](https://www.linkedin.com/in/hemanadhan-v-608843320/)

---

## 🌐 Use Cases

- Personal vehicle safety
- Fleet management & commercial transport
- Long-haul truck driver monitoring
- Low-cost alternative to OEM drowsiness systems

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

> ⭐ If this project helped you, consider starring the repo!
