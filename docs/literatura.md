# Literature review – HAIP

| # | Paper | Topic | Found on | What I use it for |
|---|---|---|---|---|
| 1 | [Bedka et al., 2010](https://doi.org/10.1175/2009JAMC2286.1) | Severe storms in satellite IR | Google Scholar | What a dangerous storm looks like in thermal images |
| 2 | [Thurairajah & Shaw, 2005](https://doi.org/10.1109/TGRS.2005.853716) | Thermal sky camera | IEEE Xplore | Calibrating the sensor and removing the sky's own glow |
| 3 | [Aebi et al., 2018](https://doi.org/10.5194/amt-11-5549-2018) | Thermal vs. visible sky cameras | Google Scholar | How to test the ground mode against a normal camera |
| 4 | [Sommer et al., 2025](https://doi.org/10.5194/amt-18-2083-2025) | Deep learning on thermal sky images | Google Scholar | Dataset and training steps for my CNN |
| 5 | [Zhang et al., 2018](https://doi.org/10.1029/2018GL077787) | Cloud classification CNN (CloudNet) | Google Scholar | Cloud classes, pre-training data, metrics |
| 6 | [Jacob et al., 2018](https://doi.org/10.1109/CVPR.2018.00286) | 8-bit quantization | IEEE Xplore | Making the model fast enough for the Pi |
| 7 | [Baller et al., 2021](https://doi.org/10.1109/IC2E52221.2021.00016) | Edge AI benchmark | IEEE Xplore | Measuring speed and power; Coral or not |
| 8 | [Abdunabiev et al., 2023](https://doi.org/10.1109/MetroInd4.0IoT57462.2023.10180026) | LoRa radiosondes | IEEE Xplore | Balloon → LoRa → ground station setup |
| 9 | [Paredes Quintanilla et al., 2021](https://doi.org/10.3390/s21041351) | Electronics flying inside clouds | Google Scholar | Reference for the PCB design and its tests |
| 10 | [Isenberg et al., 2012](https://iastatedigitalpress.com/ahac/article/id/8314) | Balloon payload thermal model | Academic High-Altitude Conference | R_th / C_th of the box and heater sizing |

## Summaries

**1. Bedka et al., 2010** (*J. Appl. Meteorol. Climatol.*)
Finds overshooting tops, the bumps a strong updraft pushes above a storm's anvil, in satellite infrared images. They show up as small, very cold spots with sharp temperature edges, and they come with hail, strong wind and tornadoes. That's basically what I want the Lepton to pick up, and it works at night too.

**2. Thurairajah & Shaw, 2005** (*IEEE Trans. Geosci. Remote Sens.*)
A ground camera with the same kind of sensor as the Lepton (uncooled microbolometer, 8–14 µm) pointed at the sky. They calibrate it against blackbodies and subtract the water-vapour glow of the sky before deciding what is cloud. I need the same correction, even more so because the background changes with altitude.

**3. Aebi et al., 2018** (*Atmos. Meas. Tech.*)
Two years of a thermal sky camera running next to normal cameras in Davos. In daytime they agree within 2 oktas 90% of the time, and the thermal one keeps working at night. Good template for testing my ground mode against a regular camera.

**4. Sommer et al., 2025** (*Atmos. Meas. Tech.*)
The closest to what I'm doing. They took their own thermal sky images and trained deep-learning models to classify and segment clouds, at around 95% pixel accuracy. I'll follow the same steps, except my model has to run on the Pi.

**5. Zhang et al., 2018** (*Geophys. Res. Lett.*)
CloudNet and the CCSN dataset: about 2,500 cloud photos in 11 classes, cumulonimbus included. I'll use it for pre-training (grayscale, resized to 160×120) and report per-class precision and recall the same way.

**6. Jacob et al., 2018** (*IEEE CVPR*)
The 8-bit integer quantization that TensorFlow Lite uses. The network runs faster on ARM CPUs and loses very little accuracy. I'll quantize my model like this and compare float vs. int8 on the Pi.

**7. Baller et al., 2021** (*IEEE IC2E*)
Benchmarks the Pi 4, Coral, Jetson Nano and a few others on inference time and power, with a method that's easy to repeat. The Coral wins for quantized models. This helps me decide whether I actually need one for 160×120 frames.

**8. Abdunabiev, Pasero & Tordella, 2023** (*IEEE MetroInd4.0&IoT*)
Tiny throwaway radiosondes (under 20 g) that send their data over LoRa to a ground station. Same chain as mine: sensors on a balloon, LoRa down, a receiver on the ground.

**9. Paredes Quintanilla et al., 2021** (*Sensors*)
Same group, the electronics side: a custom 5 × 5 cm board with low-power sensors and LoRa that flies inside clouds. Useful for my HAT chapter and for planning the bench tests.

**10. Isenberg et al., 2012** (*Academic High-Altitude Conference*)
Treats the payload box as one thermal resistance and one thermal capacitance, measures both, sizes a heater from them and checks the result against flight data. It's the R_th / C_th method from the PCB review; I'll do the same with my XPS box in the climatic chamber.
