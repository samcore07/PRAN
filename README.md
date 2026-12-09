# PRAN - Patient Routing & Admission Network
> **Real-time Emergency Healthcare Coordination, Multi-Factor Hospital Bed Routing, and AI-Powered Clinical Triage**

[![Vercel Deployment](https://img.shields.io/badge/Deployment-Vercel%20Serverless-black?logo=vercel)](https://vercel.com)
[![Leaflet GIS](https://img.shields.io/badge/Maps-Leaflet%20OSM-199900?logo=openstreetmap)](https://leafletjs.com)
[![Database](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E?logo=supabase)](https://supabase.com)
[![AI Engine](https://img.shields.io/badge/AI%20Inference-Groq%20Cloud-f55036)](https://groq.com)

---

## 📌 Overview

**PRAN** is an emergency healthcare operating system designed to eliminate "Golden-Hour" bottlenecks during critical medical emergencies. It unifies real-time hospital ICU/general bed visibility, automated AI clinical triage, live ambulance driver cockpit telemetry, GPS calibration, and geospatial hospital routing into a single zero-latency web platform.

---

## 🚀 Key Features

### 1. 🎭 Role-Based Coordination & Auth Experience
- **Three Specialized Portals:** Dedicated workflows for **Patients / Attendants**, **Ambulance Drivers / EMTs**, and **Hospital Admins**.
- **Adaptive Dark & Light Theme:** Instant theme switching with persisted preferences and responsive card proportions.
- **Emergency GPS Location Calibration:** Post-login location calibration popup supporting live browser HTML5 Geolocation as well as quick sector presets (e.g., *Salt Lake Sector V*, *New Town*, *Park Street*, *EM Bypass*, *Howrah*).

### 2. 🗺️ Interactive GIS Mapping & Navigation
- Powered by **Leaflet.js (v1.9.4)** and **OpenStreetMap (OSM)** raster tiles.
- Geodesic distance and urban ETA calculations via the **Haversine formula**.
- Dynamic dashed polyline route plotting, color-coded hospital capacity markers, and automated bounding-box zoom (`fitBounds`).

### 3. 🏥 Multi-Factor Hospital Matching Algorithm
Computes an objective suitability score ($0 - 100$) for every connected hospital in the network:

$$\text{Score} = S_{\text{distance}} (30) + S_{\text{bed}} (30) + S_{\text{load}} (20) + S_{\text{critical}} (20)$$

- **Distance Factor:** Favors facilities within $5\text{ km}$ to minimize transit time.
- **Bed Availability Factor:** Dynamically evaluates real-time ICU, Oxygen, and General bed availability.
- **Hospital Load Factor:** Weighted utilization balancing to prevent emergency department overcrowding.
- **Golden-Hour Critical Bonus:** Immediate 20-point boost for `CRITICAL` emergencies with $\text{ETA} \le 15\text{ mins}$.

### 4. 🧠 Clinical AI Emergency Triage
- Powered by **Groq Ultra-Low Latency Inference** (`openai/gpt-oss-20b` / `openai/gpt-oss-120b`).
- Instantaneous clinical assessment of vitals (SpO2, heart rate, blood pressure, AVPU) into `CODE_RED`, `CODE_YELLOW`, or `CODE_GREEN` with immediate pre-hospital action steps.
- **Failsafe Offline Engine:** Built-in deterministic clinical heuristics guarantee safe triage decisions even if API connectivity is interrupted.

### 5. 💬 Draggable AI Emergency Copilot
- Movable, viewport-clamped floating assistant with quick emergency protocol chips (*Adult CPR*, *Chest Pain*, *Stroke FAST*, *Severe Bleeding*).
- Context-aware medical guidance enriched with live hospital bed totals and user role context.

### 6. 🚑 Ambulance Driver Cockpit Simulator
- **Live Telemetry HUD:** Fuel level, oxygen tank pressure ($1,850\text{ PSI}$), AED defibrillator readiness, and cabin climate status.
- **Web Audio Siren & Chimes:** Hardware-accelerated dual-tone emergency siren synthesis using the native browser `AudioContext` (no external audio files required).
- **4-Stage Mission Lifecycle:** `Available` &rarr; `Dispatched` &rarr; `On-Scene` &rarr; `In-Transit` &rarr; `ER Handover & Bed Deduction`, with automated admission token generation (`PRAN-ER-XXXX`), one-click O2 stabilization, and Pre-Arrival Trauma Bay broadcasts.

### 7. ⚡ Real-Time Database Sync
- Backed by **Supabase PostgreSQL** with an offline-first browser `LocalStorage` cache (`pran_hospitals`, `pran_requests`) for uninterrupted operation.

---

## 🛠️ Architecture & Tech Stack

```
+---------------------------------------------------------------------------------+
|                                 CLIENT TIER                                     |
|  [Responsive Single-Page App - HTML5, CSS3, Vanilla ES6+, Web Audio API]        |
|  - Leaflet.js GIS Mapping + OpenStreetMap Raster Tiles                          |
|  - Post-Login GPS Calibration Modal + Adaptive Dark/Light Theme                 |
|  - Draggable AI Copilot Widget + Markdown Formatter                             |
|  - Ambulance Driver Cockpit Simulator (Telemetry HUD & Mission FSM)             |
|  - Offline-First LocalStorage Sync Cache (pran_hospitals, pran_requests)        |
+---------------------------------------------------------------------------------+
                                      |
                     RESTful JSON API | Vercel Serverless
                                      v
+---------------------------------------------------------------------------------+
|                           SERVERLESS BACKEND TIER                               |
|                     [Node.js 18+ on Vercel Serverless]                          |
|  - /api/health              : System health, Supabase & AI diagnostics          |
|  - /api/ai/copilot          : Interactive emergency copilot chat               |
|  - /api/ai/triage           : Structured clinical triage assessment             |
|  - /api/ai/status           : Groq model & configuration status                 |
|  - /api/ai/match-rationale  : Clinical routing explanations                     |
|  - /api/index.js            : Hospital, auth & reservation CRUD master router   |
+---------------------------------------------------------------------------------+
                     |                                       |
                     v                                       v
+-----------------------------------------+   +-----------------------------------+
|              DATABASE                   |   |             AI ENGINE             |
|        [Supabase PostgreSQL]            |   |         [Groq Cloud API]          |
|  - Hospitals & Bed Capacity             |   |  - openai/gpt-oss-20b             |
|  - Emergency Intake Requests            |   |  - Multi-model cascading fallback |
+-----------------------------------------+   +-----------------------------------+
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Backend health, database connectivity, and AI configuration status |
| `GET` | `/api/ai/status` | Active Groq model and AI capability diagnostics |
| `POST` | `/api/ai/copilot` | Context-aware emergency copilot chat completion |
| `POST` | `/api/ai/triage` | Structured clinical triage scoring and vital alerts |
| `POST` | `/api/ai/match-rationale` | AI justification for recommended hospital match |
| `GET` | `/api/hospitals` | Fetch all connected hospitals and real-time bed counts |
| `PUT` | `/api/hospitals/:id/capacity` | Update ICU/General/Oxygen bed availability |
| `GET` | `/api/requests` | Retrieve emergency intake and dispatch requests |
| `POST` | `/api/requests` | Submit a new emergency admission request |

---

## 📁 Project Structure

```text
PRAN/
├── api/                    # Vercel Serverless direct endpoints & master router
│   ├── ai/                 # copilot.js, triage.js, status.js, match-rationale.js
│   ├── health.js           # Health & DB diagnostics endpoint
│   └── index.js            # Unified API & static fallback router
├── backend/                # Express server, routes, Supabase client & business logic
│   ├── routes/             # ai.js, auth.js, hospitals.js, requests.js, triage.js
│   ├── services/           # aiService.js, routingLogic.js, triageLogic.js
│   └── server.js           # Local Node.js server entrypoint
├── frontend/               # Modularized HTML, CSS, and JS components
├── index.html              # Main SPA entrypoint
├── style.css               # Global theme & component styles
├── script.js               # Core SPA controller, GIS, Ambulance & Copilot client
├── vercel.json             # Vercel serverless functions & rewrite rules
└── package.json            # Project metadata & scripts
```

---

## ⚙️ Environment Variables

Configure the following variables in your local `.env` or Vercel Project Settings:

| Variable | Description | Recommended Default |
|---|---|---|
| `GROQ_API_KEY` | Your Groq Cloud API Key | `gsk_...` |
| `GROQ_MODEL` | Active production model ID | `openai/gpt-oss-20b` |
| `SUPABASE_URL` | Supabase project URL | `https://your-project.supabase.co` |
| `SUPABASE_ANON_KEY` | Supabase public anonymous API key | `eyJhbGci...` |

---

## 🚦 Local Development

```bash
# 1. Clone the repository
git clone https://github.com/samcore07/PRAN.git
cd PRAN

# 2. Install dependencies
npm install
cd backend && npm install && cd ..

# 3. Configure environment variables
cp .env.example .env

# 4. Start local development server
npm start
```
The app will be accessible at `http://localhost:5001`.

---

## 📄 License
MIT License. Built for emergency healthcare logistics and rapid pre-hospital clinical response.
