# HAIP – two-week plan

Started on 12 October 2026. Each interval is two weeks. Status: **N** = not started, **L** = in progress, **F** = done.

I didn't follow the guide's order exactly: the hardware design came before the bibliography, because the board had to be ordered before the winter holidays. The bibliography and synthesis were done afterwards, in December.

| # | Dates | Goal | Tasks | Proof | Status |
|---|---|---|---|---|---|
| 01 | 12 – 25 Oct | Topic and architecture | First meeting with the coordinator; concept (probe under a balloon, thermal camera, LoRa alerts), starting from the V1.1 board I drew over the summer; PCB review with a faculty professor; repo created | Repo commits of 12 Oct; topic entry in the coordinator's sheet | F |
| 02 | 26 Oct – 8 Nov | Bibliography 1–5 | Search on IEEE Xplore and Google Scholar | `docs/literatura.md` (done 19 Dec) | F |
| 03 | 9 – 22 Nov | Bibliography 6–10 | Rest of the articles | `docs/literatura.md` (done 19 Dec) | F |
| 04 | 23 Nov – 6 Dec | Synthesis and positioning; schematic V1.2 | Comparison table; schematic fixes (5 V boost, FLIR I²C, charger), new sensors and heater; PCB layout V1.2 | `docs/literatura.md`; schematic and PCB commits of 3–6 Dec | F |
| 05 | 7 – 20 Dec | Detailed design | Ground pours, battery polarity fix, GPIO24 reroute and ground vias; Gerbers; design review document; second PCB review (11 Dec) and its fixes | Commits of 6 Dec, `hardware/gerbers/`, `docs/HAIP_V1.2_design_review.docx` | L |
| 06 | 21 Dec – 3 Jan | Prototype / environment setup | Order boards and parts; Raspberry Pi OS and drivers on a bare Pi; first Lepton sky captures; fix the CNN classes (by 31 Dec) | Order confirmation; first frames in `results/` | N |
| 07 | 4 – 17 Jan | Core implementation | Solder the boards; Lepton, GPS (Airborne mode), sensor and LoRa drivers; logger; ask AACR about flight approval | Code in `src/`; photos of the boards | N |
| 08 | 18 – 31 Jan | Component integration | Bring-up of the HAT one stage at a time; ground station receiving packets; first CNN trained on the PC | Bring-up log; first model | N |
| 09 | 1 – 14 Feb | Key functions | Whole chain on the bench: camera → CNN → fusion → LoRa alert (lighter, exam session) | Demo log; packet captures | N |
| 10 | 15 – 28 Feb | Test plan finalised | Freeze the procedures in `docs/evaluare.md`; measure the real power budget; prototype ready | Updated `evaluare.md`; power log | N |
| 11 | 1 – 14 Mar | Preliminary testing | Climatic chamber, LoRa range test, CNN speed on the Pi; decide on a board revision by 8 Mar | Test logs and graphs in `results/` | N |
| 12 | 15 – 28 Mar | Optimisation / iterations | Fix what the tests showed; measure R_th / C_th and tune the heater; retrain with more data | New results; changelog | N |
| 13 | 29 Mar – 11 Apr | Comparative experiments | CNN vs. sensor-only baseline; int8 vs. float; ground mode vs. visible camera; flight approval in hand | Comparison tables in `evaluare.md` | N |
| 14 | 12 – 25 Apr | Results analysis; flight 1 | First flight (pilot) in the 18–30 Apr window; analyse its data | Flight log; first analysis | N |
| 15 | 26 Apr – 9 May | Writing and figures | Thesis chapters with the graphs; fixes after flight 1 | Draft chapters | N |
| 16 | 10 May – mid-June | Validation, revision, hand-in | Final flight (by 24 May); full draft by 31 May; coordinator review; hand-in around 15 June | Final thesis, final results | N |

## Meetings and feedback

**October – first meeting with the coordinator.** Topic agreed: an autonomous probe that detects developing storms on board and only sends alerts.

**October – PCB review with a professor from the faculty.** Notes:
- the Pi socket is mirrored when the HAT is plugged in
- add an input capacitor on the boost converter
- keep the charger parts together
- no 90° corners, proper spacing
- use a trace-width calculator for the tracks and the RF line
- enter the fab's limits in KiCad
- check the FLIR protocol against resolution and frame rate
- do the R_th / C_th thermal calculation
- parts rated −40 … +85 °C where possible
- cable glands for the camera cables
- think about a double box

All of it was addressed in V1.2 (details in the design review document).

**11 December – second PCB review.** Notes:
- solid ground under the inductors
- continuous ground under the SPI lines if they run above ~10 MHz
- no vias inside pads
- paste windows between the thermal vias if the board is machine-assembled
- all silkscreen text inside the board outline

He also worries more about overheating than cold, so I'll test hot and cold in the climatic chamber. Practice soldering on a kit first. Next contact in January, when the boards arrive.
