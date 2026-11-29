# Volt Vista

A local electricity-monitoring dashboard that displays meter readings, tracks bulb states, and explores appliance recognition from aggregate power data.

## Features

- Display voltage, current, power, and three configured bulb states.
- Receive readings over HTTP and update connected dashboards over WebSockets.
- Inspect appliance signatures using the experimental non-intrusive load monitoring (NILM) tools.
- Explore simulated historical charts and illustrative cost forecasts. The dashboard labels these separately from meter readings.

## Tech stack

Python, FastAPI, Uvicorn, NumPy, HTML, CSS, JavaScript, and Chart.js.

## Screenshots

*Placeholder for a dashboard screenshot captured with a sample reading.*

## Installation

Requires Python 3.11 or newer. The browser loads Chart.js and Font Awesome from CDNs.

```sh
git clone https://github.com/Sneha-2371/Volt-Vista-Project-.git
cd Volt-Vista-Project-
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

PowerShell activation command: `.venv\Scripts\Activate.ps1`.

## Usage

Open [the local dashboard](http://127.0.0.1:8000/dashboard/) or [the interactive API docs](http://127.0.0.1:8000/docs).

Try the dashboard with a sample reading from another terminal:

```sh
curl -X POST http://127.0.0.1:8000/api/bulb-data \
  -H 'Content-Type: application/json' \
  -d '{"voltage":230,"current":0.174,"power":40,"bulb1":true,"bulb2":false,"bulb3":false}'
```

The dashboard should show 230 V, about 0.17 A, 40 W, and one active bulb. Readings and uploaded datasets are held in memory for the running process. For an existing meter integration, use the input schemas under `/docs`. Firmware and external datasets are not included.

## Project structure

- `main.py` — meter input, live updates, and appliance analysis API
- `dashboard/` — browser interface and assets
- `requirements.txt` — Python dependencies

## License

[MIT](LICENSE)
