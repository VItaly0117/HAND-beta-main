# HAND — Weather Analytics

> Built for **NASA Space Apps Challenge 2025**.

HAND forecasts long-range weather comfort for any point on Earth. It pulls
historical **GLDAS (Global Land Data Assimilation System)** data from NASA
Earthdata, fits a time-series model per location, and turns the forecast into
a single, human-readable **WScore** (1–5) plus a plain-language description of
what conditions to expect — instead of raw numbers you'd have to interpret
yourself.

## How it works

1. **Fetch** — `predicts.py` queries NASA Earthdata (via `earthaccess`) for
   monthly GLDAS NetCDF files covering the requested bounding box and date
   range, downloading only what isn't already cached locally.
2. **Extract** — temperature, precipitation, humidity, pressure, wind speed
   and snow water equivalent are read out of each NetCDF file with `netCDF4`
   and averaged over the selected region.
3. **Forecast** — each variable is modeled independently with
   [Prophet](https://facebook.github.io/prophet), projecting monthly values
   out to the requested target date with confidence intervals.
4. **Score** — the forecasted variables are combined into a **WScore**
   (weather comfort, 1 = excellent, 5 = critical) with a supporting risk
   assessment (flood, drought, frost, heat, snow, wind).
5. **Serve** — `app.py` is a small Flask API + web UI (`templates/index.html`)
   with an interactive map for picking a location and viewing the forecast.

## Tech stack

| Layer            | Tool                                   |
|------------------|-----------------------------------------|
| Data source      | NASA Earthdata / GLDAS NOAH025 (`earthaccess`) |
| Data processing  | `netCDF4`, `numpy`, `pandas`           |
| Forecasting      | `prophet`                              |
| Backend          | `Flask`                                |
| Frontend         | HTML/CSS/JS, interactive map (`templates/index.html`) |

## Project structure

```
.
├── app.py              # Flask API + web server
├── predicts.py         # CLI: download GLDAS data, forecast, compute WScore
├── templates/
│   └── index.html      # Web UI
├── gldas_data/          # Downloaded NetCDF cache (gitignored)
├── requirements.txt
└── LICENSE
```

## Getting started

### Prerequisites

- Python 3.9+
- A free [NASA Earthdata](https://urs.earthdata.nasa.gov/users/new) account

### Setup

```bash
git clone <this-repo-url>
cd HAND-beta-main

python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

Authenticate with NASA Earthdata (creates `~/.netrc`, gitignored):

```bash
python3 -c "import earthaccess; earthaccess.login(persist=True)"
```

### Run the web app

```bash
python app.py
```

Open [http://localhost:5000](http://localhost:5000), pick a location on the
map and a target date, then request a forecast.

By default the server runs with debug mode off. For local development, enable
it explicitly:

```bash
FLASK_DEBUG=true python app.py
```

### Run a forecast from the CLI

```bash
python predicts.py \
  --lat 50.0 51.0 \
  --lon 30.0 31.0 \
  --target-date 2026-03-01 \
  --region "Kyiv, Ukraine" \
  --start 2020-01-01 \
  --end 2025-06-01
```

Add `--no-download` to reuse whatever is already cached in `gldas_data/`
instead of fetching new files.

## Notes

- Downloaded GLDAS files (`gldas_data/*.nc4`) and generated forecast CSVs
  (`forecast_*.csv`) are gitignored — they're reproducible outputs, not
  source. Re-running the app regenerates them.
- Forecast quality depends on how much historical data is available for the
  selected region; at least 12 months are required per variable.

## License

MIT — see [LICENSE](LICENSE).
