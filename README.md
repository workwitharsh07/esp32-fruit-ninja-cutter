# 🍉 ESP32 Fruit Ninja Cutter

![ESP32](https://img.shields.io/badge/ESP32-Dev%20Board-blue)
![Arduino](https://img.shields.io/badge/Arduino-IDE-00979D)
![Works Offline](https://img.shields.io/badge/Works-Offline-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

Play a fruit slicing game with a **tilt controller** you hold in your hand. An **MPU6050** sensor reads your tilt, the ESP32 makes its **own Wi-Fi hotspot** and hosts the game, and a **push button** works as the left mouse click. No internet, no app, no install.

---

## ✨ Features

- 🌐 Works fully offline, the game runs from the ESP32 itself
- 🖱️ Tilt moves a mouse-like cursor, the button is the left click
- 🍎 Hold the button to slice fruit, release to just move
- ▶️ Point at **Play** and click, no keyboard needed
- 🧲 Gentle aim assist pulls the blade toward fruit that is very close
- 💣 Combos, bombs and **Relaxed** or **Classic** difficulty
- 🎯 One-tap recenter from the settings page
- 📚 One extra library only: **WebSockets**

---

## 🛠️ Hardware Required

| Component | Quantity |
|-----------|:--------:|
| ESP32 Development Board (30-pin) | 1 |
| MPU6050 (GY-521) Module | 1 |
| 4-pin Push Button | 1 |
| Jumper Wires | 7 |
| USB Cable | 1 |

---

## 🔌 Wiring

<p align="center">
  <img src="circuit.webp" alt="Circuit Diagram" width="800">
</p>

All wires use the **right side** pins of the ESP32 (USB port at the bottom).

| Part | Pin | ESP32 Pin |
|------|-----|:---------:|
| MPU6050 | VCC | 3V3 |
| MPU6050 | GND | GND |
| MPU6050 | SCL | GPIO22 |
| MPU6050 | SDA | GPIO21 |
| Push Button | Pin on one side | GPIO4 |
| Push Button | Pin on the opposite side | GND |

The other MPU6050 pins (XDA, XCL, AD0, INT) stay empty.

> ⚠️ A 4-pin button has two sides. Pins on the same side are always connected inside, so use one pin from **each side**. If the blade cuts all the time, move the GND wire to the other side.

---

## 🚀 Setup

1. Install **Arduino IDE** and the **esp32 by Espressif Systems** board package.
2. Install the **WebSockets** library by Markus Sattler from the Library Manager.
3. Put `ninja-fruit.ino` inside a folder named `ninja-fruit` and open it.
4. Select **Tools → Board → ESP32 Dev Module** and your COM port.
5. Click **Upload**.

---

## 🎮 How to Play

1. Power the ESP32 from any USB source.
2. Connect your laptop to Wi-Fi **FruitCutter-ESP32** (password `fruitninja32`).
3. If Windows says "No internet", stay connected.
4. Open **http://192.168.4.1** in **Chrome or Edge**.
5. Hold the controller steady and press **Recenter** in the settings.
6. Tilt to point at **Play** and click the button.

| Action | What happens |
|--------|--------------|
| **Tilt** | Moves the cursor |
| **Button released** | Cursor only, nothing is cut |
| **Button held** | Blade cuts, like holding the left mouse button |
| **Single click** | Presses Play, Play again and other buttons |

> 🖱️ A normal mouse or touch screen also works at any time.

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| Page does not open | Use the FruitCutter-ESP32 Wi-Fi, type `http://`, and turn off mobile data |
| Shows sensor error | Check VCC, GND, SDA and SCL wires. If still not found, swap SDA and SCL |
| Cursor drifts | Hold still and press **Recenter** |
| Cursor too slow or too fast | Change **Pointer sensitivity** in settings |
| Blade cuts all the time | Move the button GND wire to the opposite side pin |
| Button does nothing | Check the GPIO4 wire and that you use pins from opposite sides |
| Compile error | Select ESP32 Dev Module, install the WebSockets library, and read the first `error:` line |

---

## ⭐ Support

If you found this project helpful, consider giving this repository a **⭐ Star**.

Your support helps **LifeTronix** create more open-source Arduino, ESP32, IoT, and Robotics projects.

---

## 📄 License

This project is licensed under the **MIT License**.

---

<p align="center">
Made with ❤️ by <strong>LifeTronix</strong>
</p>
