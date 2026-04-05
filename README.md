# Smart System for Reducing Vehicle Cabin Overheating

## 🚗 Project Overview
When vehicles are parked under direct sunlight, the internal cabin temperature can rapidly increase to dangerous levels (50–70°C). This causes severe passenger discomfort, damages internal electronics, and creates serious health risks for pets and children. 

This project is an **Automated Smart IoT Cooling System** that actively monitors both the internal cabin temperature and the outside weather. If the cabin gets too hot, it automatically triggers ventilation systems to push the hot air out and bring the temperature down safely.

---

## 🛠️ Technology Stack
This project seamlessly merges Embedded Hardware (IoT) with modern Web Technologies.

### Hardware Components
- **Microcontroller**: ESP32 Dev Module (C++ / Arduino Framework)
- **Primary Sensors**: 
  - **DHT22**: High-precision Temperature & Humidity module for cabin monitoring.
  - **LDR (Photoresistor)**: For sunlight intensity tracking.
- **Actuators**: 
  - **Solid State Relays (5V)**
  - **Ventilation Fans (12V)** 
  - **Window Motor Regulators**

### Software & Cloud Technologies
- **Firmware**: C++ (Compiled via Arduino IDE), fully utilizing `<WiFi.h>` and `<HTTPClient.h>`.
- **Custom Web Dashboard**: Vanilla HTML5, CSS3 (Modern Glassmorphism Design), and JavaScript.
- **External API Integrations**: OpenWeatherMap API & Browser Geolocation API (for real-time outside temperature polling and comparison).
- **Cloud Connectivity**: Blynk IoT Platform (for real-time hardware-to-mobile synchronization and remote control).

---

## ✨ Key Intelligent Features
1. **Fully Autonomous Operation**: The ESP32 continuously polls the DHT22. If the temperature hits `40°C`, it automatically engages the Relays. No user input required.
2. **Smart "Outside Air" Logic (API Integration)**: Unlike a basic thermostat, this system uses a Live Weather API to check the *outside* environment. It will **only** open the windows and run fans if the outside air is actually cooler than the inside cabin air. If it's a 45°C heatwave outside, it keeps the windows sealed to prevent making the cabin hotter!
3. **Hysteresis Shutoff Algorithm**: To prevent the fans from flickering on and off rapidly, the system intelligently loops the cooling sequence until the cabin hits `20°C`, at which point it shuts everything down to conserve battery.
4. **Premium Live Dashboard**: A locally hosted, aesthetic web application that displays real-time telemetry, color-shifting heat warnings, and fan animations.
5. **Manual Override Controls**: Allows the driver to bypass the automation algorithms through the dashboard toggle switch, forcing the fans on/off at will.

---

## 🔄 Step-by-Step System Flow
1. **Monitoring Phase**: The ESP32 reads the DHT22 sensor every 2 seconds. In the background, it fetches the Local Weather API every 10 minutes.
2. **Evaluation Phase**: The code compares `Cabin_Temp` against `Outside_Temp` and checks the hard-coded `40°C` limit.
3. **Trigger Phase**: IF `Cabin_Temp >= 40°C` AND `Outside_Temp < Cabin_Temp` -> Turn ON Cooling Relays.
4. **Cooling Phase**: 12V Fans pull fresh air into the cabin while pushing trapped hot air out. Dashboard fan animations begin spinning.
5. **Normalization Phase**: Once `Cabin_Temp` successfully drops down to `20°C` -> Turn OFF Relays. System returns to Monitoring Phase.
