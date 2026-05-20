# Plant Disease System V2 🌱

An Internet of Things (IoT) Plant Monitoring and Condition Analysis System utilizing the ESP32. This system combines environmental monitoring, AI-powered analysis, and automated irrigation control.

## 🌟 Key Features

- **Real-time Environmental Monitoring:** Continuously reads temperature, air humidity (DHT11 sensor), and soil moisture data.
- **AI-Powered Analysis (Gemini):** Integrates Google Gemini AI to fetch weather forecasts and provide actionable advice or plant condition analysis.
- **Cloud Data Storage:** Automatically synchronizes and logs sensor data (Temperature, Humidity, Soil Moisture) to **Google Sheets** via Google Apps Script.
- **Telegram Alert & Control System:** Incorporates a Telegram Bot to send daily reports, alert users of abnormal conditions, and allow remote status checks.
- **Automated Irrigation:** Integrates a Water Pump module triggered by configurable soil moisture thresholds.
- **Local Web Dashboard:** Provides an intuitive local web interface (Web Server) to monitor environmental parameters directly from a browser.
- **Cross-Platform Support (ESP32 / ESP32-CAM):** The source code supports compilation for both standard ESP32 development boards and the ESP32-CAM (for potential plant image analysis tasks).

## 💻 Hardware Architecture

- **Main Microcontroller:** ESP32 DOIT DevKit V1 / ESP32-CAM.
- **Environmental Sensor:** DHT11 (Temperature & Humidity Sensor).
- **Soil Moisture Sensor:** Analog Soil Moisture Sensor.
- **Actuator:** Relay Module + 5V/12V Water Pump.

## 🛠 Technologies & Libraries

The project is built on the **PlatformIO** ecosystem (Arduino Framework) utilizing the following primary libraries:
- `ArduinoJson`: Handles JSON data processing (for API, AI, and Sheets communication).
- `UniversalTelegramBot`: Interacts with the Telegram API.
- `DHT sensor library`: Reads data from the DHT11 sensor.
- `TFT_eSPI` & `TJpg_Decoder`: (Specifically for ESP32-CAM image processing).

## 🚀 Installation Guide

1. **Software Prerequisites**: Install [VS Code](https://code.visualstudio.com/) and the [PlatformIO IDE](https://platformio.org/) extension.
2. **Configuration**: Update the configuration parameters in `include/config.h` (or via WiFi Manager / `.env` file if using hidden configs):
   - `WIFI_SSID` and `WIFI_PASSWORD`
   - `TELEGRAM_BOT_TOKEN` and `CHAT_ID`
   - Google Gemini API Key
   - Google Script Web App URL (for logging data to Google Sheets)
3. **Google Apps Script Code**: The `Google_Script.js` file located in the root directory contains the Apps Script code. You need to deploy this script on your Google Drive (Deploy as Web App) to handle writing data to Google Sheets.
4. **Compile and Upload**: Connect the ESP32 board to your computer and click the `Upload` button on the PlatformIO toolbar.

---
*Developed by khanhnlm.*
