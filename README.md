# ESP8266 OLED Arcade Game

A compact arcade game built using an ESP8266 microcontroller, an OLED display, a buzzer, and pushbuttons.

## Components Used
* **Microcontroller:** ESP8266 (NodeMCU / Wemos D1 Mini)
* **Display:** 0.96" I2C OLED Display (SSD1306)
* **Audio:** Passive/Active Buzzer
* **Controls:** Tactile Pushbuttons (Switches)
* **Misc:** Breadboard & Jumper Wires

## Wiring / Pinout
* **OLED SDA** → `D2` (GPIO 4)
* **OLED SCL** → `D1` (GPIO 5)
* **Buzzer** → `D5` (GPIO 14) *(update with your actual pin)*
* **Buttons** → `D6`, `D7` *(update with your actual pins)*

## How to Run
1. Download `Project 1.0` from this repository (rename it to `Project_1_0.ino` if opening in Arduino IDE).
2. Install the required libraries (e.g., `Adafruit GFX` and `Adafruit SSD1306`) via the Arduino Library Manager.
3. Select your ESP8266 board and COM port, then click **Upload**.
