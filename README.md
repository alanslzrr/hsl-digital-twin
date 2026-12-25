<div align="center">

# HSL Fleet: Digital Twin of Helsinki Tram Line 4

**Live tracking, fleet simulation and arrival-time prediction**

[![Grafana 13.2.2](docs/badges/grafana.svg)](https://grafana.com/)
[![Node-RED 5.0.7](docs/badges/nodered.svg)](https://nodered.org/)
[![InfluxDB 2.7.12](docs/badges/influxdb.svg)](https://docs.influxdata.com/influxdb/v2/)
[![Mosquitto 2.1.2](docs/badges/eclipsemosquitto.svg)](https://mosquitto.org/)

**English** · [Español](README.es.md)

[Project presentation](https://alansalazar.com/projects/hsl-digital-twin/1) · [Technical report (PDF, Spanish)](docs/memoria.pdf) · [Setup guide (Spanish)](docs/puesta-en-marcha.md) · [Results (Spanish)](docs/resultados.md)

</div>

**See what a tram line is doing, predict its arrivals and try decisions before applying them.**

HSL Fleet comes from the need to understand the operation of a tram line in one place and to know what a decision would change without testing it on real vehicles. Its main value is to connect the three views that this requires: the live position of the trams, the predicted arrival and a simulator for trying orders.

The project maintains a digital representation of Helsinki tram line 4 from the public vehicle positions of HSL, the regional transport authority of Helsinki. Node-RED receives the MQTT feed, validates and normalises each message, and distributes it to a local Mosquitto broker, a live map and an InfluxDB history that Grafana queries. Three components use this data: a rule that combines weather and delays to decide on a winter plan, a LightGBM regressor that predicts the arrival time at the next stop, and a kinematic fleet simulator in which holding orders are tested without acting on real vehicles. In a live window of 20,786 predictions, the regressor obtained a lower overall mean absolute error than a distance-over-speed baseline (15.89 s against 29.39 s). The gain comes from stopped vehicles; for moving vehicles, 89.6% of the cases, the baseline is more accurate (13.64 s against 14.93 s).

![Map of Helsinki with the real trams of line 4 and the simulated vehicles moving along the same route](docs/demo/flota-simulacion.gif)

*Recording of the running system, 30 September 2026. Red tram markers are vehicles reported by HSL; yellow markers belong to the simulator.*

## Results

### Arrival-time prediction

The live evaluation covers 29 September 2026, from 13:51 to 15:54 UTC. The baseline divides the distance to the stop by the current speed, with a minimum of 1 m/s. MAE is the mean absolute error with respect to the observed arrival; lower is better.

| Evaluated cases | Cases | Baseline MAE | Model MAE |
| --- | ---: | ---: | ---: |
| All predictions | 20,786 (100%) | 29.39 s | **15.89 s** |
| Stopped vehicles, below 1 m/s | 2,165 (10.4%) | 164.86 s | **24.17 s** |
| Moving vehicles | 18,621 (89.6%) | **13.64 s** | 14.93 s |
| Moving, less than 30 s to arrival | 9,777 (47.0%) | **3.98 s** | 11.62 s |
| Moving, 30 to 60 s | 5,391 (25.9%) | 14.38 s | **11.58 s** |
| Moving, more than 60 s | 3,453 (16.6%) | 39.81 s | **29.54 s** |

- **Stopped vehicles** account for the whole overall gain. In these cases the baseline divides the distance by the minimum speed, which gives very high estimates when the vehicle is still far from the stop.
- **Moving vehicles** are predicted better by the baseline on average. The model has the higher error in the last 30 seconds before arrival and the lower error at longer horizons. The horizon is known only after the arrival, so it cannot be used to choose a method at prediction time.
- **Training data** for the evaluated model, `piloto-1`, spans about 14 minutes of one day and 8 vehicles: 6,250 rows from 29 September 2026, 12:52 to 13:06 UTC, split chronologically into 5,000 training and 1,250 test rows. On that test split the pattern was the same: 33.82 s for the baseline against 15.96 s for the model overall, and 13.89 s against 14.15 s for moving vehicles. These test figures are indicative, because some training labels may come from arrivals after the split (see [Limitations](#limitations)).

The stopped and moving rows are case-weighted means of the six groups in [`eta-vivo-2h.json`](results/eta-vivo-2h.json). The training figures are in [`eta-resultado.json`](results/eta-resultado.json).

![Grafana panel with the hourly error of the baseline and the model, and the table of error by horizon and movement state](docs/screenshots/grafana-eta-2h-corregida.jpg)

*Grafana panel of the evaluated window. Green: baseline. Yellow: model. The table lists the six groups by time to arrival and by state, moving (`en marcha`) or stopped (`parado`).*

### Fleet simulator

**Synchronisation with real vehicles.** Four simulated vehicles were paired with four real trams for thirty minutes and corrected once per minute. The position error measured before each correction, over 30 corrections per pair, had an RMSE between 102.6 m and 194.0 m ([`sincronizacion-simulacion.json`](results/sincronizacion-simulacion.json)).

**Holding a vehicle at a stop.** Four runs with the same seed and initial state compare holding times over 90 simulated minutes. Irregularity is the coefficient of variation (CV) of the spacing between vehicles; zero means even spacing.

| Holding time | Maximum CV | CV ≤ 0.3 sustained for 5 minutes after the held stop |
| --- | ---: | --- |
| 0 s, control | 0.599 | Not applicable |
| 60 s | 0.713 | Yes, although irregularity increases again later |
| 120 s | 0.782 | No |
| 240 s | 0.930 | No |

In this configuration, longer holding times worsen regularity. The runs use a synthetic route and one random seed, and contain no passenger data, so they do not identify an optimal holding time ([`simulacion-experimentos.json`](results/simulacion-experimentos.json)).

## Architecture

![Architecture: HSL and Open-Meteo feed Node-RED, which distributes data to Mosquitto, Worldmap and InfluxDB; Grafana queries InfluxDB](docs/diagrams/arquitectura.en.svg)

| Component | Technology | Function |
| --- | --- | --- |
| Acquisition and rules | Node-RED | Subscribes to HSL, validates and normalises messages, queries Open-Meteo and evaluates the rules |
| Distribution | Eclipse Mosquitto (MQTT) | Publishes the latest state of each vehicle as retained messages |
| Map | `node-red-contrib-web-worldmap` | Shows real and simulated vehicles in separate layers |
| History | InfluxDB 2 | Stores positions, stop events, weather, predictions and errors |
| Dashboards | Grafana | Displays delays, active vehicles, winter-plan decisions and prediction error |
| Arrival-time service | Python, LightGBM, pandas, scikit-learn | Trains the model, publishes predictions and scores them on arrival |
| Fleet simulator | Python, `paho-mqtt` | Moves simulated vehicles, applies scenarios and executes holding orders |

The four services run in Docker Compose. The two Python components are separate processes connected to the local broker.

**Data quality.** The validator requires valid JSON, GPS origin, coordinates within the Helsinki area, a speed between 0 and 45 m/s and a timestamp within 30 seconds of the clock. Rejected messages go to a separate output with the reason.

**Winter plan.** The rule activates when snow is present or forecast and the average delay has worsened by more than 90 seconds with respect to one hour earlier. Missing or expired data produce an invalid decision, which is distinguished from a negative one.

**Arrival-time service.** Seven features describe each position: delay, speed, hour, day of the week, distance to the stop, average delay of the line and snowfall. Each prediction is stored with its vehicle, trip and stop, and is scored when HSL reports the corresponding arrival.

**Simulation and holding loop.** The simulator advances in one-second steps along a route reconstructed from two complete observed trips. Cruising speed, stop time and stop spacing were calibrated from the same data. The holding rule authorises an order only for simulated vehicles, with a recent irregularity value not above 0.3.

![Closed loop: the real fleet updates the kinematic twin, its metrics feed the holding rule, and the rule returns a holding order to the twin](docs/diagrams/simulacion.en.svg)

## Repository structure

```text
.
├── compose.yaml          Mosquitto, Node-RED, InfluxDB and Grafana services
├── flows/                Node-RED flow (hsl.json) and simulation functions
├── src/
│   ├── eta_ml.py         Arrival-time data preparation, training, inference and evaluation
│   └── sim_flota.py      Kinematic fleet simulator
├── infra/                Broker configuration, Node-RED image, Grafana dashboards
├── data/                 HSL stops and reconstructed route of line 4
├── results/              Aggregated metrics, simulation traces and test records
├── scripts/              Calibration, experiments, figures and publication checks
├── tests/                JavaScript and Python tests
└── docs/                 Report, setup guide, MQTT contract, diagrams and screenshots
```

The detailed documentation is in Spanish: [technical report](docs/memoria.md), [setup guide](docs/puesta-en-marcha.md), [MQTT contract](docs/contrato-mqtt.md), [results](docs/resultados.md) and [simulation](docs/simulacion.md).

## Getting started

### Tests

The tests require Node.js 20 or later and Python 3.11 or later. They need no containers or additional packages.

```sh
node --test tests/*.test.cjs
python3 -m unittest discover -s tests -p "test_*.py"
python3 scripts/verificar_publicacion.py
```

The first two commands run 61 isolated cases, 43 in JavaScript and 18 in Python. The third checks the published files and the consistency of the recorded metrics.

### Services

```sh
cp .env.example .env
```

Set `INFLUX_TOKEN`, `INFLUX_PASSWORD` and `GRAFANA_PASSWORD` in `.env`, then start the services. The badges at the top show the versions verified during development; the tags in `compose.yaml` may resolve to later ones.

```sh
docker compose config --quiet
docker compose up -d --build
```

1. Open Node-RED at `http://localhost:1880` and import `flows/hsl.json`.
2. Enter the token from `.env` in the **InfluxDB flota** configuration node and deploy the flow.
3. Open the map at `http://localhost:1880/worldmap` and Grafana at `http://localhost:3000`, with the user `lab` and the password set in `.env`.

### Simulator

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

python src/sim_flota.py --ruta data/ruta-linea-4.json \
  --velocidad 7.8665 --dwell 22.3 --paradas-cada 370.535 \
  --vehiculos 4 --run-id my-run
```

A scenario change is sent from another terminal:

```sh
docker compose exec mosquitto mosquitto_pub -t sim/cmd \
  -m '{"run_id":"my-run","escenario":"nieve"}'
```

### Arrival-time model

The trained weights are not included. A new model requires positions and arrivals recorded by the running system, with `ETA_DESDE` in `.env` set to the start of the recording.

```sh
set -a; source .env; set +a
python src/eta_ml.py entrenar   # train
python src/eta_ml.py servir     # serve predictions
```

Training saves a model only when the matched data span at least one hour and include enough test cases more than 30 seconds from arrival.

### Report

```sh
bash docs/pdf/build.sh
```

The build requires Pandoc, LaTeX with `latexmk`, `rsvg-convert` and Python 3, and writes `docs/memoria.pdf`.

## Limitations

- The arrival-time model was trained on about 14 minutes of one day and evaluated on the same day and line. The results do not extend to other days, lines or weather conditions.
- The 20,786 predictions are consecutive estimates from the same trips, not independent cases.
- The training set of `piloto-1` matched each position with the next arrival of the vehicle, without checking stop and trip, and could include arrivals later than the chronological split. The live evaluation is not affected: it checks vehicle, trip and stop. A corrected training run did not replace the model because its data covered only 0.06 hours.
- There was no snow in the recorded data. The winter plan was activated only in a controlled test with synthetic input, and the effect of snow on arrival time could not be learned.
- The distance to the stop is measured in a straight line, not along the track.
- The simulator uses evenly spaced stops and a single cruising speed. It does not model traffic signals, passenger demand by stop or the commercial timetable.
- The local broker accepts anonymous, unencrypted connections. The ports are bound to `127.0.0.1`, and the configuration is not suitable for exposure to the Internet.
- Individual position histories and model weights are kept outside the repository, so the arrival-time metrics can be inspected but not recomputed from raw data.

## Context and authorship

Author: Alan Salazar. The project was developed as the second practical assignment of the Digital Twins course, in the fourth year of the degree in Intelligent Systems Engineering at UIE, A Coruña, Spain.

## Licence and data

The code is released under the [MIT licence](LICENSE). The stops and the route come from HSL through Digitransit (© Digitransit 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), and the weather data from [Open-Meteo](https://open-meteo.com/). The MIT licence does not cover these data or the university logo included in the report.
