# HAIP – High-Altitude IoT Probe

Bachelor thesis, Faculty of Automation and Computers, Politehnica University of Timișoara, 2026–2027

**Author:** Adrian-Mihai Popescu
**Coordinator:** Conf. dr. ing. Răzvan Bogdan

## What it is

HAIP is a probe that watches clouds with a thermal camera and tries to spot a storm cloud (cumulonimbus) while it's still forming. A small neural network runs on a Raspberry Pi 4, so the decision is made on the device. Only a short alert and some telemetry go to the ground over LoRa.

It can sit on the ground pointed at the sky, or fly under a weather balloon up to about 30 km.

## How it's built

- Raspberry Pi 4 with my own HAT (KiCad 10, 2 layers, 56.5 × 65 mm). The HAT has:
  - battery charger (BQ25895) and 5 V boost (TPS61022)
  - LoRa radio (RFM95W)
  - GPS (SAM-M8Q)
  - connectors for the FLIR Lepton 3.5 thermal camera and the sensors (BME280, MS5611, MLX90614)
  - a heater driver
- Runs on 3 × 18650 cells, inside an insulated XPS box.
- Software in Python: drivers, a TensorFlow Lite CNN, a fusion score, logging, and the LoRa ground station.

The full description and architecture are in [docs/proiect.md](docs/proiect.md).

## Documentation

| File | What's in it |
|---|---|
| [docs/proiect.md](docs/proiect.md) | Problem, objectives, architecture, hardware and software, scope, risks |
| [docs/literatura.md](docs/literatura.md) | 10 papers: reading notes, comparison table, where HAIP fits |
| [docs/evaluare.md](docs/evaluare.md) | Metrics, test procedures, baselines and results |
| [docs/plan-bilunar.md](docs/plan-bilunar.md) | Two-week plan with status, and notes from meetings |
| [docs/HAIP_V1.2_design_review.docx](docs/HAIP_V1.2_design_review.docx) | Board V1.2: every change from V1.1 and all the calculations |

## Repository layout

```
hardware/          KiCad project (schematic, PCB) and gerbers/ with the fabrication files
docs/              documentation (above)
src/               software for the Pi and the ground station
tests/             tests
results/           test logs, graphs and flight data
requirements.txt   Python dependencies
```

## Status (December 2026)

- **Board V1.2:** designed and reviewed; fabrication files in `hardware/gerbers/`.
- **Next:** order the boards and parts, set up the software on a bare Pi, and start collecting thermal sky images for the CNN.
- **How to run:** the software comes in January, and so do the instructions for running it.

## Opening the hardware

Open `hardware/Licenta.kicad_pro` in KiCad 10. The fabrication files (Gerbers and drill files) are in `hardware/gerbers/`.
