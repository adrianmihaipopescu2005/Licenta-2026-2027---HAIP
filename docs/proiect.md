# HAIP – project description

## Context and problem

Cumulonimbus clouds are behind most of the violent summer storms we get: hail, strong gusts, flash floods. The trouble is that they grow upwards very fast, and in the early stage you can't really tell them apart from an ordinary cumulus if you're looking from a ground station. Satellites see them from above, but with pixels a few kilometres wide and a new image every 5–15 minutes. Radar only catches them once there's already precipitation inside.

So there's a gap in the first part of a storm's life, where a cheap sensor that sits close to the cloud and recognises it on the spot could give an earlier warning.

Who it's for: farmers, local authorities, organisers of outdoor events, small airfields. Anyone who needs a warning for one specific place, not a regional forecast.

HAIP tries to fill that gap with a thermal camera and a small neural network running on the device itself. It only sends a short LoRa message to the ground when it thinks a dangerous cloud is forming. It works in two modes:

- **Ground mode:** a fixed station pointed at the sky. Cheap, runs every day, easy to repeat.
- **Flight mode:** the same electronics in an insulated box under a weather balloon, up to about 30 km. This is the hard test: cold, low pressure, battery only, and a radio link that can't carry images.

## Objectives

| # | Objective | How I'll know it's done |
|---|---|---|
| O1 | A custom Raspberry Pi 4 HAT that powers and connects everything from a battery | Board V1.2 built, 5 V rail within 4.96–5.24 V, every sensor answers on its bus |
| O2 | A CNN that classifies Lepton frames on the Pi | F1 ≥ 0.80 on the convective class on held-out days; under 100 ms per frame on the Pi 4 CPU |
| O3 | Event-driven alerts over LoRa | ≥ 90 % of packets received over a full test; alert reaches the ground within 10 s of the decision |
| O4 | Electronics survive the flight | Inside of the box stays between 0 and 40 °C for a 5 h mission (climatic chamber, then flight) |
| O5 | Ground mode works for days without me touching it | ≥ 7 days continuous run, false alarms per day counted |

The targets are my starting values; I'll adjust them with the coordinator after the first measurements. Details of every test are in [evaluare.md](evaluare.md).

Deliverables: the KiCad project and fabrication files, the software in `src/`, the trained model and the dataset I collect, test logs and graphs in `results/`, the flight data, and the thesis.

## Architecture

```mermaid
flowchart LR
    subgraph Payload["Payload (Raspberry Pi 4 + HAIP HAT)"]
        L[FLIR Lepton 3.5<br/>160×120 thermal] -- SPI --> P[Pre-processing]
        P --> C[CNN<br/>TFLite int8]
        S[BME280 · MS5611 · MLX90614] -- I²C --> F
        G[SAM-M8Q GPS] -- UART --> F
        C --> F[Fusion score]
        F -- score > threshold --> A[Alert]
        F --> T[Telemetry<br/>position, altitude, state]
        A --> R[RFM95W LoRa<br/>869.5 MHz]
        T --> R
        F --> SD[(SD card log)]
    end
    R -. LoRa .-> GS[Ground station<br/>LoRa receiver + laptop]
```

How it works:

- The Lepton sends frames over SPI. Each frame is normalised and goes through the CNN, which gives a probability for each cloud class.
- The fusion score mixes that probability with the temperature pattern of the frame and the pressure trend: `Score = w1·P_CNN + w2·S_temp + w3·S_pres`, starting with 0.50 / 0.35 / 0.15. Later the weights get fitted with logistic regression on labelled data.
- Everything is logged raw to the SD card. Over the radio go only small telemetry packets every few seconds (position, altitude, battery, state) and an alert flag when the score passes the threshold. No images ever go over LoRa.

Power path on the HAT: 3 × 18650 in parallel → BQ25895 charger / power path → SYS → TPS61022 boost to 5.1 V → Pi. The sensors run from the Pi's 3.3 V. A heater on SYS is switched by a MOSFET from a PWM pin.

## Hardware and software

| Part | What it does |
|---|---|
| Raspberry Pi 4 | Runs everything: drivers, CNN, fusion, logging |
| HAIP HAT (own design, KiCad 10) | Battery charger, 5 V boost, sensor connectors, LoRa, heater driver |
| FLIR Lepton 3.5 + breakout v2 | Thermal camera, main input for the CNN |
| BME280 | Temperature, humidity, pressure (low altitude) |
| MS5611 | Pressure down to 10 mbar (high altitude) |
| MLX90614 | IR thermometer, cloud temperature |
| u-blox SAM-M8Q | GPS, set to Airborne mode (works up to 50 km) |
| RFM95W | LoRa radio, 869.525 MHz, 20 dBm |
| BQ25895 / TPS61022 | Charger and power path / boost converter to 5.1 V |
| 3 × 18650 cells | About 37 Wh, with protection and a 5 A fuse |
| Box | Double box with 5 cm XPS between the walls, reflective lining |
| Balloon kit | 1000 g latex balloon, helium, 1.2 m parachute |

Software: Raspberry Pi OS Lite (64-bit), Python 3, TensorFlow / Keras for training, TensorFlow Lite runtime on the Pi, NumPy and OpenCV for pre-processing, my own drivers for the Lepton (VoSPI), the sensors and the LoRa module. KiCad 10 for the board, Git and GitHub for everything else.

Licences: KiCad is GPL, TensorFlow is Apache 2.0. Any public dataset I use for pre-training gets its licence checked before use.

Rough cost: the electronics and sensors come to about 2,000–2,500 lei. With the balloon, helium, parachute and box the whole project lands somewhere between 6,000 and 11,000 lei, depending on the balloon and on how many flights I do.

## What's in and what's out

In:
- design, build and bring-up of the HAT
- drivers, logging, telemetry and the ground station
- a CNN trained on my own Lepton images, running on the Pi
- ground tests (bench, climatic chamber, LoRa range) and one or two flights

Out:
- forecasting where a storm will go
- a network of several probes
- combining my data with satellite or radar data
- automatic recovery of the payload

Resources I have: the UPT lab (soldering stations, climatic chamber), my coordinator, and the PCB review I did with a professor from the faculty.

## Risks

| Risk | What I do about it |
|---|---|
| Not enough convective clouds in winter for the dataset | Start collecting now on a bare Pi, pre-train on public datasets, collect heavily in April–May |
| Lepton, radio and Pi are not rated for −55 °C | Insulated box keeps the inside above 0 °C; tested in the climatic chamber before flying |
| The board doesn't work first time (QFN soldering, layout) | Bring up one stage at a time; a fallback build with ready-made modules so the software work doesn't wait |
| Flight approval (AACR / ROMATSA) takes long | Ask in January; choose launch site and date so the path stays in Romania |
| GPS stops reporting above 12 km | Switch the receiver to Airborne mode at every boot |
| Weather doesn't allow a flight in the window | Two windows (April and May) with backup dates; ground mode results don't depend on flying |
