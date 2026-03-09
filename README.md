# Cold Chain Monitoring for Perishable Goods

An IoT-based system that monitors temperature and humidity in real time using an ESP8266 microcontroller and DHT11 sensor, displays readings on a 16x2 LCD, and uploads data to the ThingSpeak cloud platform with threshold-based alerts.

---

## Hardware Requirements

| Component | Description |
|---|---|
| ESP8266 (NodeMCU) | Microcontroller with built-in WiFi |
| DHT11 Sensor | Temperature and humidity sensor |
| 16x2 I2C LCD Display | Displays real-time readings (I2C address: 0x27) |
| Breadboard + Jumper Wires | For circuit connections |

## Wiring

| DHT11 Pin | ESP8266 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DATA | D4 |

The LCD connects via I2C — SDA to D2, SCL to D1, VCC to 3.3V, GND to GND.

---

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP8266 board package installed in Arduino IDE
- The following libraries (install via Library Manager):
  - `ESP8266WiFi`
  - `ThingSpeak` by MathWorks
  - `LiquidCrystal_I2C` by Frank de Brabander
  - `DHT sensor library` by Adafruit

---

## Setup

### 1. ThingSpeak Channel
1. Create a free account at [thingspeak.com](https://thingspeak.com)
2. Create a new channel with two fields:
   - Field 1: Temperature
   - Field 2: Humidity
3. Copy your **Channel ID** and **Write API Key**

### 2. Configure the Sketch
Open the `.ino` file and update these values at the top:

```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

unsigned long channelID = YOUR_CHANNEL_ID;
const char* writeAPIKey = "YOUR_WRITE_API_KEY";
```

You can also adjust the alert thresholds:

```cpp
float maxTemp = 30;   // degrees Celsius
float maxHum  = 70;   // percent
```

### 3. Upload
1. Connect the ESP8266 to your computer via USB
2. In Arduino IDE, select **Board:** `NodeMCU 1.0 (ESP-12E Module)` and the correct **Port**
3. Click **Upload**

---

## How It Works

1. On boot, the ESP8266 connects to WiFi and displays the connection status on the LCD.
2. Every 20 seconds, it reads temperature and humidity from the DHT11 sensor.
3. Readings are shown on the LCD in the format:
   ```
   Temp: 27.50
   Humi: 60.00
   ```
4. Data is sent to ThingSpeak cloud (Field 1 = temperature, Field 2 = humidity).
5. If either value exceeds the defined threshold, an alert is printed to the Serial Monitor.

---

## Cloud Dashboard

After uploading data, the ThingSpeak dashboard shows:
- **Field 1 Chart** — Temperature over time
- **Field 2 Chart** — Humidity over time
- Live gauge widgets showing the latest readings

Access your channel at: `https://thingspeak.com/channels/YOUR_CHANNEL_ID`

---

## Alert Thresholds

| Parameter | Default Limit |
|---|---|
| Temperature | > 30°C |
| Humidity | > 70% |

Alerts are currently printed to the Serial Monitor at 115200 baud. These can be extended to trigger emails or push notifications via ThingSpeak's React and ThingHTTP features.

---

## Project Report

The full project report (`L_T_CIA3.docx`) covers:
- System architecture and workflow
- Hardware component descriptions
- Cloud integration details
- Results, advantages, limitations, and future improvements

---

## Future Improvements

- Add GPS tracking for in-transit monitoring
- Integrate gas sensors for spoilage detection
- Build a mobile app for remote alerts
- Add predictive analytics for spoilage forecasting
- Send email/SMS alerts using ThingSpeak webhooks
