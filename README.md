# Vajra

Vajra is a real-time drone swarm simulation with a live dashboard. A FastAPI backend runs the simulation loop and streams the world state over a WebSocket; a React frontend draws the map and shows metrics, logs and coordination data as the run unfolds.

It is a study project for comparing rule-based swarm coordination strategies: the same scenario can be run at three coordination levels and the outcome compared through the recorded metrics.

## How it works

- The frontend opens a WebSocket to `/simulation` and sends commands (`start`, `pause`, `resume`, `reset`).
- The backend advances the simulation at roughly 60 ticks per second and sends a full state snapshot after every tick: drones, ground assets, visual events, metrics, an event log and the current coordination pairs.
- Coordination level and playback speed are changed through small REST endpoints.
- When a run is reset, a summary row is appended to `backend/simulation_results.csv` (git-ignored).

### Coordination levels

All three levels are rule-based; no model is trained or called.

| Level | Behaviour |
|-------|-----------|
| Basic | Each friendly drone reacts to whichever opposing drone is nearest. |
| Normal | Drones prioritise opposing drones that are closing on a ground asset, without coordinating with each other. |
| Advanced | The swarm splits into guardians that stay near the assets and hunters that are allocated one-to-one by estimated time to intercept. Simulated data-link messages appear in the communication panel. |

## Tech stack

- **Backend:** Python, FastAPI, WebSockets, Pydantic, NumPy
- **Frontend:** React 19 (Create React App), Tailwind CSS 3

## Project structure

```
backend/
  main.py                      FastAPI app and CORS setup
  api/
    simulation_endpoints.py    WebSocket loop and scenario list
    config_endpoints.py        World size, speed and coordination level
  core/config.py               Simulation constants
  manager/simulation_manager.py  World state, update loop, metrics, CSV export
  services/
    ai_service.py              The three coordination strategies
    physics_service.py         Movement and intercept maths
    scenario_service.py        Scenario presets and custom force generation
  schemas/                     Pydantic models
frontend/
  src/
    App.js                     Dashboard layout
    hooks/useSimulation.js     WebSocket client with auto-reconnect
    components/                Map, control panel, metrics, logs
    assets/                    Sprites
```

## Running it

You need Python 3.10+ and Node.js 18+.

**Backend**

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The API runs on http://localhost:8000, with interactive docs at http://localhost:8000/docs.

**Frontend**

```bash
cd frontend
npm install
npm start
```

The dashboard opens on http://localhost:3000. The backend URL is currently hardcoded to `localhost:8000`.

## API

| Method | Path | Purpose |
|--------|------|---------|
| WS | `/simulation` | Command channel and state stream |
| GET | `/api/scenarios` | List scenario presets |
| GET | `/config/world` | World width and height |
| POST | `/config/speed` | Set the speed multiplier, body `{"multiplier": 2}` |
| POST | `/config/ai_level` | Set the coordination level, body `{"level": "advanced"}` |

## Known limitations

- The dashboard starts runs from custom drone counts only. The scenario presets are listed by the API but cannot be started yet.
- Speed and coordination level are global to the server, so they are shared by every connected browser tab.
- The simulation clock follows wall-clock time, so it keeps counting while a run is paused.
- There are no automated tests.
