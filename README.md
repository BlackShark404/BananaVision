# BananaVision

**Intelligent Banana Classification, Finger Counting & Spoilage Prediction System**

BananaVision is a full-stack edge-station web application that classifies Philippine banana cultivars (*Lakatan*, *Latundan*, *Cardaba*) and ripeness stages (*Unripe*, *Semi Ripe*, *Ripe*, *Overripe*) using computer vision (YOLO26), estimates shelf life using Random Forest Regression combined with live Arduino DHT22 temperature/humidity telemetry, and provides real-time inventory, analytics, supplier verification, QR traceability, and label printing.

## Tech Stack

### Backend
- **Framework:** FastAPI (Python 3.11+) + SQLAlchemy (async) + Alembic
- **Database:** PostgreSQL 15+ (tested on PostgreSQL 17)
- **Computer Vision:** Ultralytics YOLO26 (`banana_yolo26m.pt` classifier + `yolo26n.pt` banana pre-detector / OOD gate)
- **Machine Learning:** scikit-learn Random Forest Regression (`spoilage_rfr.joblib`) with continuous post-scan storage exposure adjustment
- **Real-time & Hardware:** WebSockets, multi-camera OpenCV capture, Arduino DHT22 serial reader, thermal label printing

### Frontend
- **Framework:** React 19 + TypeScript + Vite
- **Styling:** Tailwind CSS v4 + shadcn/ui + `lucide-react` icons
- **Charts & Utilities:** Recharts, `@zxing/browser` QR/barcode scanning, Excel (`.xlsx`) & PDF (`.pdf`) exports

## Prerequisites

- **Python** 3.11+ (`python3` / `python`)
- **Node.js** 18+ and `npm`
- **PostgreSQL** 15+ running locally (with a database created, e.g., `bananavision`)
- *(Optional Hardware)* Up to 4 USB webcams, Arduino Uno + DHT22 sensor, thermal label printer

## Quick Start

### 1. Create the PostgreSQL database

Create a PostgreSQL database (for example, `bananavision`) and note its username, password, host, and port:

```sql
CREATE DATABASE bananavision;
```

### 2. Run initial setup

**macOS / Linux:**
```bash
./setup.sh
```

**Windows:**
```cmd
setup.bat
```

The setup script creates `backend/.env` (with generated secret keys) and `frontend/.env`, creates `backend/venv`, installs Python and Node dependencies, and optionally seeds demo data.

### 3. Configure bootstrap admin credentials

In `backend/.env`, set a temporary bootstrap admin password (12–72 characters) for first-time initialization:

```env
BOOTSTRAP_ADMIN_USERNAME=admin
BOOTSTRAP_ADMIN_PASSWORD=ChangeMeToASecurePassword123!
```

Initialize or upgrade the database schema (also runs automatically on server startup):

```bash
cd backend
# macOS/Linux: source venv/bin/activate
# Windows:     venv\Scripts\activate
python -m app.core.migrations
```

*(Optional — development/demo data only)* To populate sample suppliers, intakes, and scans:

```bash
# macOS / Linux
./seed.sh

# Windows
seed.bat
```

### 4. Start the application

**Development mode (hot reload):**
```bash
# macOS / Linux
./dev.sh

# Windows
dev.bat
```

**Production / Kiosk mode:**
```bash
# macOS / Linux
./start.sh

# Windows
start.bat
```

- **Frontend UI:** `http://localhost:5173`
- **Backend API:** `http://localhost:8000`
- **API Docs (Swagger UI):** `http://localhost:8000/docs`

Press `Ctrl+C` in the terminal to stop both servers cleanly.

## Project Structure

- `backend/` — FastAPI server, Alembic migrations, ML model loading (`app/ml/`), camera/sensor/printer services, and test suite.
- `frontend/` — React + TypeScript + Vite web interface (Kiosk, Dashboard, Scan Logs, Inventory, Analytics, Quality Control, Admin Settings, Public QR View).
- `arduino/` — Arduino Uno firmware (`dht22_sensor/dht22_sensor.ino`) for DHT22 temperature/humidity serial telemetry.
- `deploy/` — Production reverse-proxy (`Caddyfile`), production env template, and Tailnet launch scripts.
- `docs/` — Architecture, guides, data dictionary, schema DDL (`bananavision_schema_current.sql`), and documentation index (`docs/README.md`).

## Arduino DHT22 Sensor Setup

1. Wire the **DHT22 Data Pin** to **Digital Pin 2** on the Arduino Uno (with power/ground).
2. Open `arduino/dht22_sensor/dht22_sensor.ino` in the Arduino IDE.
3. Install the **DHT sensor library** by Adafruit from Library Manager.
4. Upload the sketch to the Arduino Uno.
5. Set `SENSOR_SERIAL_PORT` in `backend/.env` (e.g., `/dev/ttyUSB0` on Linux, `/dev/cu.usbmodem...` on macOS, or `COM3` on Windows).

## Documentation

- [Documentation Index](docs/README.md)
- [Installation Guide](docs/guides/INSTALLATION_GUIDE.md)
- [User Guide](docs/guides/USER_GUIDE.md)
- [Backend & Migrations Reference](backend/README.md)
- [Current Database Schema DDL](docs/bananavision_schema_current.sql)
