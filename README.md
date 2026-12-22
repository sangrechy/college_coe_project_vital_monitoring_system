# 📡 Edge AI Wearable Health Monitor

An **ESP32-S3 based wearable health monitoring system** that collects ECG, heart-rate/SpO₂ optical, precision temperature, and 6-axis motion data from multiple sensors. The collected data is processed on the edge, where embedded Random Forest AI models perform ECG rhythm, stress, and fusion classification. Results are streamed over **Bluetooth Low Energy (BLE)** at **20 Hz** to either the **FastAPI + React web dashboard** or the **standalone Android app** (direct BLE + local SQLite). A separate simulator is included for testing without the physical wearable.

> **📱 Android App Available:** A standalone Kotlin / Jetpack Compose Android app is included in [`system/interface/android_app/`](system/interface/android_app/) — download the prebuilt APK (`EdgeAI-Wearable-v1.2.apk`) from [**GitHub Releases**](https://github.com/sangrechy/college_coe_project_vital_monitoring_system/releases/latest) (connects directly to the ESP32-S3 over BLE, no laptop required).

---

# 📸 Project Images

<div align="center">

<img width="850" alt="Edge AI Wearable Health Monitor" src="https://github.com/user-attachments/assets/f4e5d72b-f06f-4d34-8394-02a7ae7d833e" />

<br><br>

<img width="500" alt="Wearable Setup 1" src="https://github.com/user-attachments/assets/10d5982e-85c3-40f6-b865-a8a75438ef01" />

<br><br>

<img width="300" alt="Wearable Setup 2" src="https://github.com/user-attachments/assets/fd39f5d5-ba74-451b-b020-ba7a455e9960" />
<img width="300" alt="Wearable Setup 3" src="https://github.com/user-attachments/assets/6867e67f-5ece-426a-b807-85cbc8eced1d" />

</div>

---

# 🎥 Demo

### 🌐 Web Dashboard

<div align="center">

<img width="800" alt="Dashboard Demo 1" src="https://github.com/user-attachments/assets/4666d9b0-704f-4773-9263-22572835c88e" />

<br><br>

<img width="800" alt="Dashboard Demo 2" src="https://github.com/user-attachments/assets/336baab3-113e-4879-8640-57cf76702220" />

<br><br>

<img width="800" alt="Dashboard Demo 3" src="https://github.com/user-attachments/assets/143551f8-1c14-4855-9701-238f2be0face" />

<br><br>

<img width="800" alt="Dashboard Demo 4" src="https://github.com/user-attachments/assets/85bcf956-f952-42e1-9c0f-5279ae5bf862" />

</div>

### 📱 Android App

<div align="center">

<img width="260" alt="Android App Demo 1 - Overview" src="https://github.com/user-attachments/assets/dd07e658-aa29-4c2e-83e1-f37ddd57a302" />&nbsp;&nbsp;<img width="260" alt="Android App Demo 2 - ECG Monitor" src="https://github.com/user-attachments/assets/e6407c3d-cfec-441d-9644-a753434ad98d" />&nbsp;&nbsp;<img width="260" alt="Android App Demo 3 - AI Results" src="https://github.com/user-attachments/assets/0d067d9a-ea1c-40b9-9e7d-800a05a4fe7e" />

</div>

---

# 📁 Project Directory Structure

```text
college_coe_project_vital_monitoring_system/
│
├── start.sh                        # One-command launcher for backend + React dashboard
├── dataset/                        # Training datasets
├── docs/                           # Project documentation
├── system/
│   │
│   ├── interface/
│   │   ├── backend/                # FastAPI + Bleak BLE + SQLite + WebSocket
│   │   │   ├── main.py
│   │   │   ├── ble_client.py
│   │   │   ├── database.py
│   │   │   ├── models.py
│   │   │   ├── websocket_manager.py
│   │   │   └── requirements.txt
│   │   ├── frontend/               # React 18 + Recharts clinical web dashboard
│   │   │   ├── package.json
│   │   │   ├── public/
│   │   │   └── src/
│   │   ├── android_app/            # Standalone Kotlin / Jetpack Compose Android app (APKs in Releases)
│   │   │   └── app/
│   │   ├── ble_bridge/
│   │   ├── wi_backend/
│   │   ├── wi_start.bat
│   │   └── README.md
│   │
│   ├── firmware/
│   │   └── edge_ai_firmware/       # ESP32-S3 firmware + embedded Edge AI models
│   │       ├── edge_ai_firmware.ino
│   │       ├── ble_backend.cpp / .h
│   │       ├── ecg_predict.cpp / .h & ecg_forest_export.inc
│   │       ├── stress_predict.cpp / .h & stress_forest_export.inc
│   │       └── fusion_predict.cpp / .h
│   │
│   ├── demo/
│   │   ├── edgeai_simulator/       # Hardware-free telemetry simulator
│   │   │   ├── main.py
│   │   │   ├── simulator.py
│   │   │   ├── history.py
│   │   │   ├── requirements.txt
│   │   │   └── run.sh
│   │   └── demo_server/
│   │       └── server.py
│   │
│   └── ml/                         # ML training & C model export scripts
│       ├── ecg/
│       ├── stress/
│       ├── fusion/
│       └── exports/
│
└── README.md
```

---

# 🌐 Web Dashboard Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/sangrechy/college_coe_project_vital_monitoring_system.git
cd college_coe_project_vital_monitoring_system
```

### 2. Run Both Backend & Frontend (Recommended)

```bash
./start.sh
```

This automatically sets up the Python virtual environment, installs dependencies if missing, and launches both services:
* **Backend API**: `http://localhost:8000`
* **React Dashboard**: `http://localhost:3000`

Press `Ctrl+C` to stop both cleanly.

### Manual Run (Alternative)

**Terminal 1 — Backend:**

```bash
cd system/interface/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

**Terminal 2 — Frontend:**

```bash
cd system/interface/frontend
npm install
npm start
```

Check backend health:

```bash
curl http://localhost:8000/api/status
```

---

# 📱 Android App

A standalone **Kotlin / Jetpack Compose** Android companion app is included for monitoring directly from a phone **without needing a laptop or backend server**.

**Location:**

```text
system/interface/android_app/
```

**Features:**
* Connects directly to `EdgeAI_Wearable` over BLE (auto-scan / connect)
* Live ECG waveform, Heart Rate, SpO₂, HRV, temperature, motion, and on-device Edge AI results
* Local SQLite history storage on the phone

**Install Prebuilt APK:**

Download and install `EdgeAI-Wearable-v1.2.apk` from [**GitHub Releases**](https://github.com/sangrechy/college_coe_project_vital_monitoring_system/releases/latest).

**Build from Source (Optional):**

```bash
cd system/interface/android_app
./gradlew assembleDebug
```

---

# 🔧 ESP32-S3 Firmware Installation

The ESP32-S3 firmware is located at:

```text
system/firmware/edge_ai_firmware/edge_ai_firmware.ino
```

**Required Arduino Libraries** (install via Arduino IDE Library Manager or `arduino-cli`):
* `SparkFun MAX3010x Pulse and Proximity Sensor Library`
* `Adafruit TMP117`
* `Adafruit NeoPixel`
* ESP32 Arduino Core 4.0+ (uses built-in native `BLE.h`)

* Open in **Arduino IDE** (or compile via `arduino-cli` with **ESP32-S3**, partition scheme **`huge_app`**, and **`USB CDC On Boot: Enabled`**).
* Select the ESP32-S3 board and USB port, then upload.
* Open Serial Monitor at **`115200 baud`** to inspect live sensor & Edge AI output.

---

# 🔌 Hardware Pinout (Prototype)

## 🫀 AD8232 — ECG

| AD8232 | ESP32-S3 |
| ------ | -------- |
| OUTPUT | GPIO 4   |
| LO+    | GPIO 5   |
| LO-    | GPIO 6   |
| VCC    | 3.3V     |
| GND    | GND      |

## ❤️ MAX30102 — Heart Rate / SpO₂ Optical Sensor

| MAX30102 | ESP32-S3 |
| -------- | -------- |
| SDA      | GPIO 8   |
| SCL      | GPIO 9   |
| VCC      | 3.3V     |
| GND      | GND      |

**I2C Address:** `0x57` (400 Hz internal / 100 Hz FIFO averaged)

## 🌡️ TMP117 — High-Precision Temperature

| TMP117 | ESP32-S3 |
| ------ | -------- |
| SDA    | GPIO 8   |
| SCL    | GPIO 9   |
| VCC    | 3.3V     |
| GND    | GND      |

**I2C Address:** `0x48`

## 🏃 MPU6500 — 6-Axis Motion / Acceleration

| MPU6500 | ESP32-S3 |
| ------- | -------- |
| SDA     | GPIO 8   |
| SCL     | GPIO 9   |
| VCC     | 3.3V     |
| GND     | GND      |

**I2C Address:** `0x68` (`WHO_AM_I = 0x70`)

## 💡 Onboard Status RGB LED (NeoPixel)

| Peripheral | ESP32-S3 |
| ---------- | -------- |
| NeoPixel   | GPIO 48  |

* **Rainbow**: Standby (waiting for real signal)
* **Green**: Healthy
* **Amber**: Stressed / Monitor
* **Pulsing Red**: Cardiac Alert / High Risk

All I2C sensors share `SDA → GPIO 8` and `SCL → GPIO 9`.

---

# 📶 BLE Connection & Configuration

| Setting | Value |
| ------- | ----- |
| **Device Name** | `EdgeAI_Wearable` |
| **Service UUID** | `12345678-1234-1234-1234-123456789001` |
| **Characteristic UUID** | `12345678-1234-1234-1234-123456789002` |
| **Current Device Address** | `44:B1:76:CE:D9:ED` |
| **Telemetry Rate** | `20 Hz` (every 50 ms, MTU 512) |

To change the target BLE MAC address for the laptop backend, edit `system/interface/backend/ble_client.py`:

```python
DEVICE_NAME = "EdgeAI_Wearable"
DEVICE_ADDRESS = "44:B1:76:CE:D9:ED"

SERVICE_UUID = "12345678-1234-1234-1234-123456789001"
CHARACTERISTIC_UUID = "12345678-1234-1234-1234-123456789002"
```

---

# 🧪 Simulator (No Hardware Required)

The simulator allows testing the dashboard **without the ESP32-S3 hardware**.

**Location:** `system/demo/edgeai_simulator/`

### Install & Run

```bash
cd system/demo/edgeai_simulator
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

Then start the frontend in another terminal:

```bash
cd system/interface/frontend
npm install
npm start
```

Open `http://localhost:3000`.

### Data Flow

**Real Hardware (Laptop Dashboard):**
```text
ESP32-S3 (Edge AI) → BLE (20 Hz) → FastAPI Backend → WebSocket → React Dashboard
```

**Real Hardware (Mobile):**
```text
ESP32-S3 (Edge AI) → Direct BLE (20 Hz) → Android App (Kotlin / Compose + SQLite)
```

**Simulator:**
```text
Simulator → FastAPI → WebSocket → React Dashboard
```

---

# 🛠️ Troubleshooting

### Backend not starting
```bash
cd system/interface/backend
source venv/bin/activate
python3 main.py
```

### ESP32 not detected
Check that:
* ESP32-S3 is powered on
* Bluetooth is enabled on your laptop/phone
* `EdgeAI_Wearable` is advertising
* `DEVICE_ADDRESS` in `system/interface/backend/ble_client.py` matches your ESP32-S3

### Dashboard shows no data
Make sure both services are running (`./start.sh`):
```text
Backend  → http://localhost:8000
Frontend → http://localhost:3000
```
If the ESP32-S3 is unavailable, run the simulator in `system/demo/edgeai_simulator/`.
