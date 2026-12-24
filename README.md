<div align="center">

# LunaSight

**Decision intelligence for landing near the lunar south pole**

[Overview](#overview) · [Metrics](#key-metrics) · [Getting Started](#getting-started) · [Roadmap](#roadmap)

</div>

---

## Overview

Near the lunar south pole the Sun and Earth stay close to the horizon, so terrain strongly affects both power and communication. Choosing **where** to land is closely tied to choosing **when**.

LunaSight is designed to compare candidate sites and dates using the geometry of the Sun, the Earth and the terrain. It is built for **planners, educators and learners**, with a focus on supporting decisions rather than only viewing the Moon.

> [!IMPORTANT]
> LunaSight is a prototype. Analysis results currently come from a mock engine (`backend/mock_data.py`) and must not be used as real mission data.

## Key metrics

| Metric | Meaning |
|---|---|
| Sunlit hours | Time the Sun is above the local terrain horizon |
| Longest darkness | Longest continuous period without sunlight |
| Earth visible hours | Time a direct line to Earth is available |
| Longest blackout | Longest continuous period without Earth visibility |
| Solar power (Wh/m²) | Estimate for a flat panel at 25% efficiency |

## Repository structure

```
LunaSight/
├── backend/              # Python: data models, engine adapter, mock engine
├── lunapath-app/         # TypeScript: horizon polar plot, types, site data
├── lunasight-frontend/   # React 2D map and 3D view, demo Express server
└── test_horizon_profile.json
```

## Tech stack

- **Backend:** Python, Pydantic
- **Frontend:** React, TypeScript, Leaflet, proj4, Three.js (React Three Fiber)
- **Demo server:** Node.js, Express
- **Assistant configuration:** xAI Grok, with Google Gemini and OpenAI as fallbacks

## Preset sites (backend)

| ID | Name | Latitude | Longitude |
|---|---|---|---|
| `shackleton_rim` | Shackleton Crater Rim | -89.9 | 129.0 |
| `de_gerlache_rim` | de Gerlache Rim | -88.5 | -87.0 |
| `malapert_massif` | Malapert Massif | -86.0 | 0.0 |
| `connecting_ridge` | Connecting Ridge | -89.4 | -137.0 |
| `test_horizon_site` | Solar Horizon Benchmark Site | -85.0 | 45.0 |

Custom coordinates are supported for latitudes from -90° to -80°.

## Getting started

The repository does not yet include the full web app setup (`package.json`, app entry points or the Python API server). These parts can be run today.

### Mock analysis (Python)

```bash
git clone https://github.com/WorkRohit02/LunaSight.git
cd LunaSight/backend
pip install pydantic
python -c "from engine_api import full_analysis; print(full_analysis({'site_name': 'shackleton', 'start_time': '2027-01-15T00:00:00Z', 'duration_hours': 720}))"
```

### Demo server (Node.js)

From the repository root:

```bash
cd lunasight-frontend
npm install express cors body-parser
node server.cjs
```

The server runs on port 4000 by default.

### Environment variables

`backend/.env.example.txt` lists the settings for the AI assistant (`XAI_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`). The code that uses them is not in this repository yet. Never commit your `.env` file.

## Data models

`backend/schemas.py` defines the shared data format (version 1.0) for sites, terrain horizon, ephemeris, analysis results, date-delay scenarios (+1 day, +7 days, +1 lunar cycle) and comparison of up to three scenarios.

## Roadmap

- Replace the mock engine with a real science engine using LOLA elevation data and JPL Horizons ephemerides
- Add the API server and the AI assistant
- Complete the frontend setup and connect it to the backend
- Add automated tests
