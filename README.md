# 👏 Sound-Activated Bulb (Clap Switch) — Arduino Project

A clap-controlled light switch built with an Arduino Uno and a sound sensor module. Clap twice within 400ms to toggle the bulb ON or OFF — no physical switch needed!

---

## 📽️ How It Works

The sound sensor detects claps and sends a digital signal to the Arduino. The sketch counts the number of claps within a 400ms window. If exactly **two claps** are detected, it toggles the relay (and the onboard LED on pin 13) to switch the bulb on or off.

---

## 🧰 Components Required

| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| KY-038 Sound Sensor Module | 1 |
| 5V Relay Module | 1 |
| LED (indicator, optional) | 1 |
| Resistor 220Ω (for LED) | 1 |
| Jumper Wires | As needed |
| Bulb + holder (AC or DC load) | 1 |

---

## 🔌 Circuit Connections

| Sound Sensor Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| DO (Digital Out) | Digital Pin 8 |

| Relay Module Pin | Arduino Pin |
|---|---|
| IN | Digital Pin 7 |
| VCC | 5V |
| GND | GND |

> The onboard LED on **Pin 13** acts as a status indicator — it mirrors the relay state.

Refer to `Sound_Sensor_circuit.png` for the full wiring diagram.

---

## 💻 Code Logic

```
Two claps within 400ms  →  Toggle relay & LED
```

- Clap detection uses a 50ms debounce gap between claps to avoid false triggers.
- The relay is active-LOW: `LOW` = bulb ON, `HIGH` = bulb OFF.
- `status_lights` boolean tracks the current state of the bulb.

---

## 📁 File Structure

```
sound-activated-bulb/
├── Sound_activated_bulb.ino   # Arduino sketch
├── Sound_Sensor_circuit.png   # Wiring diagram
└── README.md                  # Project documentation
```

---

## 🚀 Getting Started

1. Wire up the components as shown in the circuit diagram.
2. Open `Sound_activated_bulb.ino` in the [Arduino IDE](https://www.arduino.cc/en/software).
3. Select **Board:** Arduino Uno and the correct **Port**.
4. Click **Upload**.
5. Clap twice — your bulb toggles!

> **Tip:** Use the blue potentiometer on the KY-038 module to adjust the sensitivity of the sound sensor.

---

## ⚠️ Safety Note

If you are controlling an **AC mains bulb** through the relay, exercise extreme caution. Ensure all high-voltage connections are properly insulated. This project is for educational purposes only.

---

## 👤 Author

Made as a college project.  
Feel free to fork, modify, and build on this! ⭐
