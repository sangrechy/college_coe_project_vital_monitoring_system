# Edge AI Wearable Health Monitor — Interface

Full-stack laptop dashboard (`backend/` + `frontend/`) **and standalone Android app** (`android_app/`) for the ESP32-S3 Edge AI Wearable.

> **Mobile-only use (no laptop required):** Download `EdgeAI-Wearable-v1.2.apk` from [**GitHub Releases**](https://github.com/sangrechy/college_coe_project_vital_monitoring_system/releases/latest) to connect directly to `EdgeAI_Wearable` over BLE with local SQLite history.

## Architecture

```text
ESP32-S3 (BLE Peripheral, On-Device Edge AI)
    ├── Direct BLE (20 Hz) ──► Android App (Kotlin / Jetpack Compose + SQLite)
    │
    └── BLE Notifications (20 Hz)
            ↓
        Python Backend (BLE Central)
          ├─ Bleak   — BLE connection & notification handler
          ├─ FastAPI — REST API + WebSocket server
          └─ SQLite  — local historical storage
            ↓  WebSocket (ws://localhost:8000/ws)
        React Frontend
          ├─ 6-page dashboard (Overview, ECG Monitor, Vital Signs, AI Results, Historical Trends, Device Status)
          └─ Recharts — live & historical graphs
```

## Tech Stack

| Layer        | Technology               | Purpose                                |
|--------------|--------------------------|----------------------------------------|
| BLE          | Bleak                    | Cross-platform BLE in Python           |
| Backend      | FastAPI + Uvicorn        | Async REST API + WebSocket server      |
| Storage      | SQLite                   | Zero-config local history storage      |
| Real-time    | WebSocket                | Push live telemetry to browser tabs    |
| Web Frontend | React 18 + Recharts      | Clinical dashboard & live charts       |
| Android App  | Kotlin + Jetpack Compose | Standalone mobile BLE client + SQLite  |

## Requirements

- Python 3.8+
- Node.js 16+
- Bluetooth adapter (laptop) or Android device with BLE

## Quick Start

### Option 1 — One-Command Launcher (Linux/macOS)

From the repository root:

```bash
./start.sh
```

Starts both the FastAPI backend (`http://localhost:8000`) and React dashboard (`http://localhost:3000`). Press `Ctrl+C` to stop both.

### Option 2 — Manual Start

**Terminal 1 — Backend:**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

**Terminal 2 — Frontend:**

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:3000`.

### Option 3 — Standalone Android App

Download and install `EdgeAI-Wearable-v1.2.apk` from [**GitHub Releases**](https://github.com/sangrechy/college_coe_project_vital_monitoring_system/releases/latest).

Or build from source:

```bash
cd android_app
./gradlew assembleDebug
```

### Connect to ESP32-S3

1. Power on the ESP32-S3 wearable (`EdgeAI_Wearable`)
2. In the web UI, go to **Device Status** (or open the Android app)
3. Click **Connect** — or use **Scan for Devices** to pick by MAC address

## Project Structure

```text
system/interface/
├── backend/
│   ├── main.py               ← FastAPI app, REST endpoints, WebSocket
│   ├── ble_client.py         ← Bleak BLE client with auto-reconnect
│   ├── database.py           ← SQLite schema (with SpO2 migration) and queries
│   ├── websocket_manager.py  ← Multi-client WebSocket broadcast
│   ├── models.py             ← Pydantic data models
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── App.js            ← Router, page wiring
│   │   ├── index.js
│   │   ├── hooks/
│   │   │   └── useWearable.js      ← WebSocket + REST hook
│   │   ├── utils/
│   │   │   └── labels.js           ← AI class labels & zone helpers
│   │   ├── styles/
│   │   │   └── global.css          ← Clinical light theme tokens & layout
│   │   └── components/
│   │       ├── shared/
│   │       │   ├── Sidebar.js
│   │       │   ├── Icon.js
│   │       │   └── ChartTooltip.js
│   │       └── pages/
│   │           ├── Overview.js
│   │           ├── ECGMonitor.js
│   │           ├── VitalSigns.js
│   │           ├── AIResults.js
│   │           ├── HistoricalTrends.js
│   │           └── DeviceStatus.js
│   └── package.json
│
├── android_app/
│   └── app/                  ← Kotlin / Jetpack Compose source (APKs in GitHub Releases)
│
├── ble_bridge/
├── wi_backend/
├── wi_start.bat
└── README.md
```

## REST API Reference

| Method | Endpoint              | Description                          |
|--------|-----------------------|--------------------------------------|
| GET    | `/api/status`         | System status, BLE state, packet rate|
| GET    | `/api/latest`         | Most recent health packet            |
| GET    | `/api/history`        | Paginated history (`?limit=&offset=`)|
| GET    | `/api/history/ecg`    | ECG trend (`?minutes=N`)             |
| GET    | `/api/history/vitals` | Vitals trend (`?minutes=N`)          |
| POST   | `/api/ble/scan`       | Scan for BLE devices                 |
| POST   | `/api/ble/connect`    | Connect (`?address=XX:XX:…`)         |
| POST   | `/api/ble/disconnect` | Disconnect                           |
| DELETE | `/api/history`        | Clear all records                    |
| WS     | `/ws`                 | Live telemetry WebSocket             |

## WebSocket Payload

```json
{
  "type": "live_data",
  "timestamp": "2026-11-28T10:30:00.123",
  "packet_rate": 20.0,
  "ble_connected": true,
  "signal_quality": "Good",
  "data": {
    "raw":      { "ecg": 2048, "temp": 36.42, "ir": 84210, "red": 71230, "spo2": 97.4, "ax": 210, "ay": -90, "az": 16120 },
    "features": { "ecg_filt": 2040, "rr": 832.0, "hr": 72.0, "hrv": 48.3, "motion": 1.02 },
    "ai":       { "ecg_class": 0, "stress_class": 0, "status": 0 }
  }
}
```

## AI Class Reference (Signal-Gated Edge AI)

| Code | ECG Class (MIT-BIH) | Stress Class (WESAD) | Fusion Status       |
|------|---------------------|----------------------|---------------------|
| `-1` | No Signal           | No Signal            | Waiting for Signal  |
| `0`  | Normal              | Baseline             | Healthy             |
| `1`  | PVC                 | Stress               | Stressed / Monitor  |
| `2`  | PAC                 | Amusement            | Cardiac Alert       |
| `3`  | LBBB                | Meditation           | High Risk           |
| `4`  | RBBB                | —                    | —                   |
| `5`  | Other Abnormal      | —                    | —                   |

## BLE Details

- **Device name**: `EdgeAI_Wearable`
- **MAC address**: `44:B1:76:CE:D9:ED` (configurable in `backend/ble_client.py`)
- **Service UUID**: `12345678-1234-1234-1234-123456789001`
- **Characteristic UUID**: `12345678-1234-1234-1234-123456789002`
- **Protocol**: BLE Notifications (MTU 512)
- **Rate**: 50 ms / 20 Hz

## Notes

- All data stays **100% local** — no cloud, no external services.
- The SQLite database file (`backend/health_data.db`) is created automatically on first run.
- The backend auto-reconnects to the BLE device if the connection drops.
