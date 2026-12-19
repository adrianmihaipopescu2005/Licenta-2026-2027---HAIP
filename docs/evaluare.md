# HAIP – evaluation plan

Every objective from [proiect.md](proiect.md) gets a number I can measure. The targets below are where I'm starting from; they'll be adjusted with the coordinator once I have the first real measurements. Results go in `results/`, one folder per test, with the raw logs and the script that makes the graph.

## Metrics

| Area | What I measure | Unit | How | Compared against | Target |
|---|---|---|---|---|---|
| CNN accuracy | Precision, recall, F1 per class; confusion matrix | – | Test set from days the model never saw in training | Sensor-only logistic regression; CNN alone vs. fused score | F1 ≥ 0.80 on the convective class |
| Alert quality | Probability of detection, false alarms | %, alarms/day | Ground mode, frames labelled by hand with a phone photo of the same sky | Same baselines as above | POD ≥ 0.85, false alarms counted per day |
| Speed on the Pi | Time per frame, frames per second, CPU load | ms, fps, % | 1000 frames, timed on the Pi, repeated 3 times | float32 vs. int8 model | < 100 ms per frame (int8) |
| End-to-end alert | Time from frame to packet received on the ground | s | Timestamps on the Pi and on the ground station (both on GPS time) | – | ≤ 10 s |
| Power | Power draw idle, with CNN running, while transmitting | W, Wh | USB / bench power meter on the battery input | My power budget (4.5 W) | Battery lasts ≥ 5 h |
| 5 V rail | Output voltage, ripple, overshoot on SW and VOUT | V, mV | Multimeter and scope at 0.5, 1.5 and 2 A load | TPS61022 datasheet and my calculation (5.10 V) | 4.96–5.24 V, overshoot < 6 V |
| LoRa link | Packet delivery ratio, RSSI, SNR vs. distance | %, dBm, dB, km | Range test on the ground, then the whole flight | My link budget | ≥ 90 % packets received |
| Thermal | Inside temperature over a mission; R_th and C_th of the box | °C, K/W, J/K | Climatic chamber run on battery; heat-step test for R_th / C_th (method from Isenberg et al.) | My flight simulation | Inside 0–40 °C; model within ±5 K of the measurement |
| Sensors | Pressure and temperature error | hPa, °C | In the climatic chamber next to a reference instrument; MS5611 vs. BME280 vs. GPS altitude in flight | Reference instrument | Pressure within 2 hPa |
| Robustness | Unplanned reboots, recovery time, behaviour when a sensor is unplugged | count, s | 5 h bench run; pull each sensor cable while running; drop the battery voltage | – | No unplanned reboot; watchdog brings it back within 60 s |
| Ground mode | Uptime and false alarms over days | %, alarms/day | Run outside for at least 7 days, compare with a normal camera (as in Aebi et al.) | Visible camera next to it | Uptime ≥ 95 % |

## Data I need

- **Thermal sky frames:** raw 14-bit Lepton frames with GPS time. Each one has a phone photo of the same sky so I can label it. I'm aiming for 300–500 per class, spread over many days so one day doesn't dominate.
- **Pre-training data:** public visible-light cloud photos (CCSN), converted to grayscale and 160 × 120.
- **Logs:** pressure, temperature, humidity, GPS, battery voltage, CPU temperature, inside temperature, all once per second.
- **Radio logs:** for every packet, the sequence number on the Pi side and RSSI / SNR on the ground side. The delivery ratio comes from the missing sequence numbers.

## Test procedures

1. **Bring-up (January).** Power from a current-limited bench supply on the battery connector. Check the 5 V rail, then scope SW / VOUT under load. Then each sensor on its own, then all together.
2. **CNN on the Pi (January–March).** Train on the PC, convert to int8 TFLite, run the 1000-frame timing test, and compare accuracy before and after quantization.
3. **LoRa range (March).** Ground station fixed, payload carried away along a road with line of sight. Log RSSI, SNR and packet loss every few kilometres.
4. **Climatic chamber (March).** Full payload in the box, on its own battery, at the coldest setting. Run a whole mission (at least 5 h) and log everything. Also do the heat-step test for R_th and C_th, and test the hot case (sunny launch pad, around 55 °C inside).
5. **Ground mode (April–May).** At least 7 days outside next to a visible camera. Count alerts, check them against the photos, and log uptime.
6. **Flights (April and May).** Everything above, measured in real conditions. After landing, replay the logged frames through the model to compare with what it decided live.

## Results

Filled in as the tests are done.

| Test | Date | Result | Files |
|---|---|---|---|
| Bring-up | – | – | – |
| CNN accuracy | – | – | – |
| Speed on the Pi | – | – | – |
| Power | – | – | – |
| LoRa range | – | – | – |
| Climatic chamber | – | – | – |
| Ground mode | – | – | – |
| Flight 1 | – | – | – |
| Flight 2 | – | – | – |
