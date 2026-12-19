# HAIP – literature review

Ten papers, found on IEEE Xplore and Google Scholar. For each one I wrote down what problem it tackles, how, on what data or hardware, what came out, where it falls short, and what I take from it for HAIP.

## Comparison table

| # | Paper | Method / technology | Metrics / results | Limitation · what I take |
|---|---|---|---|---|
| 1 | [Bedka et al., 2010](https://doi.org/10.1175/2009JAMC2286.1) | Satellite IR (11 µm), brightness-temperature gradients + model tropopause | Checked against CloudSat / CALIPSO; 5-year GOES climatology | Only sees tops, km-wide pixels · the cold, sharp-edged signature of a severe storm |
| 2 | [Thurairajah & Shaw, 2005](https://doi.org/10.1109/TGRS.2005.853716) | Ground IR camera, 320×240 microbolometer, 8–14 µm | Cloud statistics vs. active sensors and a visible imager, day and night | Needs water-vapour data for the correction · calibration and sky-emission removal |
| 3 | [Aebi et al., 2018](https://doi.org/10.5194/amt-11-5549-2018) | Hemispherical thermal camera vs. two visible cameras, 2 years in Davos | Within 2 oktas for 90 % of daytime data; works at night | Cloud cover only, no cloud types · how to validate my ground mode |
| 4 | [Sommer et al., 2025](https://doi.org/10.5194/amt-18-2083-2025) | Deep learning (classification + segmentation) on own ground IR images | ~95 % mean pixel accuracy | Made for astronomy cloud cover, no power or size limits · the dataset and training pipeline |
| 5 | [Zhang et al., 2018](https://doi.org/10.1029/2018GL077787) | CNN (CloudNet) on the CCSN dataset, 11 classes | Precision, recall, F-measure per class; beats older hand-made features | Visible photos, not thermal · classes, pre-training data, metrics |
| 6 | [Jacob et al., 2018](https://doi.org/10.1109/CVPR.2018.00286) | 8-bit integer quantization with quantization-aware training | Better speed/accuracy trade-off on ARM CPUs (ImageNet, COCO) | Tested on standard datasets only · how I shrink the model for the Pi |
| 7 | [Baller et al., 2021](https://doi.org/10.1109/IC2E52221.2021.00016) | Benchmark of Pi 4, Coral, Jetson Nano, Tinker Edge R, Arduino | Inference time, power; Coral best for quantized models | Room temperature, mains power · method for my speed/power tests |
| 8 | [Abdunabiev et al., 2023](https://doi.org/10.1109/MetroInd4.0IoT57462.2023.10180026) | Network of light (< 20 g) LoRa radiosondes + receiver station | Network and receiver design and tests | Point measurements, no imaging, no on-board decision · the balloon → LoRa → ground chain |
| 9 | [Paredes Quintanilla et al., 2021](https://doi.org/10.3390/s21041351) | Custom 5 × 5 cm board, low-power sensors, LoRa, flies inside clouds | Tests confirm the board works and sends in near real time | Warm, low clouds; no camera or computer · PCB design and bench tests |
| 10 | [Isenberg et al., 2012](https://iastatedigitalpress.com/ahac/article/id/8314) | Lumped thermal model (R and C) of a balloon payload, on/off heater | Two models checked against flight data | Single-node model, short flights · R_th / C_th of my box, heater sizing |

## Reading notes

### 1. Bedka et al., 2010
K. Bedka, J. Brunner, R. Dworak, W. Feltz, J. Otkin, T. Greenwald, *J. Appl. Meteorol. Climatol.* 49, 181–202. DOI [10.1175/2009JAMC2286.1](https://doi.org/10.1175/2009JAMC2286.1)

- **Problem:** finding overshooting tops automatically. These are the bumps a strong updraft pushes above a storm's anvil, and they come with hail, strong wind and tornadoes.
- **Method:** uses only the 11 µm infrared channel. A top is a small spot much colder than the anvil around it, with a sharp temperature edge. A weather-model tropopause temperature is used as a reference.
- **Data:** satellite imagery (MODIS for tuning, GOES-12 for the climatology), checked against CloudSat radar and CALIPSO lidar.
- **Results:** it works day and night, and the climatology shows a lot of these tops happen at night.
- **Limits:** from space, with pixels a few km wide, small or young storms are easy to miss.
- **For HAIP:** this is the signature I want the Lepton to recognise, seen from much closer.

### 2. Thurairajah & Shaw, 2005
B. Thurairajah, J. A. Shaw, *IEEE Trans. Geosci. Remote Sens.* 43(9). DOI [10.1109/TGRS.2005.853716](https://doi.org/10.1109/TGRS.2005.853716)

- **Problem:** getting cloud statistics continuously, day and night, from the ground.
- **Method:** an infrared camera looking up. They calibrate it against blackbodies and subtract the glow of the water vapour in the air before deciding what's cloud.
- **Data:** a 320 × 240 uncooled microbolometer at 8–14 µm (same type of sensor as the Lepton), at sites in Alaska and Oklahoma.
- **Results:** good agreement with active sensors day and night. The visible whole-sky imager does much worse at night.
- **Limits:** the correction needs humidity data from radiosondes or a radiometer.
- **For HAIP:** I need the same kind of correction, more so because the background changes as the balloon climbs.

### 3. Aebi et al., 2018
C. Aebi, J. Gröbner, N. Kämpfer, *Atmos. Meas. Tech.* 11, 5549–5563. DOI [10.5194/amt-11-5549-2018](https://doi.org/10.5194/amt-11-5549-2018)

- **Problem:** can a thermal camera measure cloud cover as well as the usual visible ones?
- **Method:** a hemispherical thermal camera (IRCCAM) running next to two commercial visible cameras and a radiation-based method, for two years.
- **Data:** Davos, Switzerland.
- **Results:** in daytime the two agree within 2 oktas for 90 % of the data, and the thermal camera keeps working at night.
- **Limits:** it only gives cloud cover, not cloud type, and it's from one site.
- **For HAIP:** a ready-made way to test my ground mode: run it next to a normal camera for weeks and compare.

### 4. Sommer et al., 2025
K. Sommer, W. Kabalan, R. Brunet, *Atmos. Meas. Tech.* 18(9), 2083. DOI [10.5194/amt-18-2083-2025](https://doi.org/10.5194/amt-18-2083-2025)

- **Problem:** recognising and outlining clouds automatically in ground thermal images.
- **Method:** deep-learning models for classification and segmentation.
- **Data:** their own thermal sky captures.
- **Results:** around 95 % mean pixel accuracy; good enough for long-term monitoring.
- **Limits:** built to check the sky for an astronomy experiment. It doesn't deal with storms, or with running on a small battery-powered device.
- **For HAIP:** the closest to my CNN. I follow the same steps (own images, labelling, training, metrics) but have to fit the model on the Pi.

### 5. Zhang et al., 2018
J. Zhang, P. Liu, F. Zhang, Q. Song, *Geophys. Res. Lett.* 45(16), 8665–8672. DOI [10.1029/2018GL077787](https://doi.org/10.1029/2018GL077787)

- **Problem:** classifying cloud types from ground photos.
- **Method:** a CNN called CloudNet.
- **Data:** the CCSN dataset they put together, about 2,500 photos in 11 classes (10 cloud types, cumulonimbus included, plus contrails).
- **Results:** better than the older methods with hand-made features. Reported per class with precision, recall and F-measure.
- **Limits:** visible photos only.
- **For HAIP:** pre-training data (converted to grayscale, 160 × 120), a starting point for my classes, and the way I'll report results.

### 6. Jacob et al., 2018
B. Jacob et al., *IEEE/CVF CVPR 2018*, 2704–2713. DOI [10.1109/CVPR.2018.00286](https://doi.org/10.1109/CVPR.2018.00286)

- **Problem:** neural networks are too slow for phones and small CPUs.
- **Method:** run the whole network with 8-bit integers, and train with the quantization simulated so accuracy holds up. This is what TensorFlow Lite int8 is based on.
- **Data:** ImageNet and COCO, on ARM phone CPUs.
- **Results:** faster than floating point for the same accuracy, even on MobileNets.
- **Limits:** only tested on standard datasets; small models still lose a bit of accuracy.
- **For HAIP:** I quantize my CNN this way, then compare float and int8 on the Pi for accuracy and speed.

### 7. Baller et al., 2021
S. P. Baller, A. Jindal, M. Chadha, M. Gerndt, *IEEE IC2E 2021*. DOI [10.1109/IC2E52221.2021.00016](https://doi.org/10.1109/IC2E52221.2021.00016)

- **Problem:** how well do small edge boards actually run neural networks?
- **Method:** the same models and frameworks on several boards, measuring inference time and power, with a method meant to be reused.
- **Data / hardware:** Raspberry Pi 4, Google Coral Dev Board, Jetson Nano, Asus Tinker Edge R, Arduino Nano 33 BLE.
- **Results:** the Coral is the best for quantized TensorFlow models, both in time and power.
- **Limits:** lab conditions only; no cold, no battery, no real application.
- **For HAIP:** I use their way of measuring. It also tells me whether I really need a Coral for 160 × 120 frames, or the Pi CPU is enough.

### 8. Abdunabiev, Pasero & Tordella, 2023
S. Abdunabiev, E. Pasero, D. Tordella, *IEEE MetroInd4.0&IoT 2023*, 78–83. DOI [10.1109/MetroInd4.0IoT57462.2023.10180026](https://doi.org/10.1109/MetroInd4.0IoT57462.2023.10180026)

- **Problem:** measuring what happens inside and around clouds with many cheap probes at once.
- **Method:** a cluster of throwaway radiosondes that send their data over LoRa to a receiving station.
- **Data / hardware:** radiosondes under 20 g each, on small balloons.
- **Results:** the paper presents the network and the receiver station, and how they were tested.
- **Limits:** point measurements only. No images, and no decision made on board.
- **For HAIP:** the same chain as mine (sensors on a balloon, LoRa down, receiver on the ground). Useful for my packet design and ground station.

### 9. Paredes Quintanilla et al., 2021
M. E. Paredes Quintanilla, S. Abdunabiev, M. Allegretti, A. Merlone, C. Musacchio, E. G. A. Pasero, D. Tordella, F. Canavero, *Sensors* 21(4), 1351. DOI [10.3390/s21041351](https://doi.org/10.3390/s21041351)

- **Problem:** electronics small and light enough to fly inside clouds and send data live.
- **Method:** a custom 5 × 5 cm board with low-power sensors and a LoRa radio.
- **Results:** their tests confirm the board measures and transmits in near real time.
- **Limits:** made for warm, low clouds and a tiny power budget. No camera and no real computer on board.
- **For HAIP:** the closest hardware paper to my HAT. I use it to structure the PCB chapter and the bench tests.

### 10. Isenberg et al., 2012
D. R. Isenberg, B. M. Rookaird, J. Weisshaupt, J. Smith, B. Winterling, *3rd Academic High-Altitude Conference*. [Link](https://iastatedigitalpress.com/ahac/article/id/8314)

- **Problem:** keeping a balloon payload warm enough.
- **Method:** model the box as one thermal resistance and one thermal capacitance. Measure both at launch altitude and at high altitude, then size an on/off heater from the resistance.
- **Results:** both versions of the model (with and without the pressure change) were checked against recorded flight data.
- **Limits:** one lumped node for the whole payload, and short flights. It's a conference paper, not a journal one.
- **For HAIP:** this is the R_th / C_th method from my PCB review. I'll do the same with the XPS box in the climatic chamber and use it to set the heater.

## Where HAIP fits

| | Sees the cloud | Where | Decides on its own | How often you can use it |
|---|---|---|---|---|
| Satellite IR [1] | Tops, km-wide pixels | Space | No | Always, but coarse |
| Ground thermal cameras [2]–[4] | Bases, one spot | Fixed site | Mostly no | Every day, cheap |
| LoRa radiosondes [8], [9] | Point readings, no image | Inside clouds | No | One flight at a time |
| **HAIP** | Thermal image + pressure / temperature | Ground station and in flight | Yes, CNN + fusion score, sends only alerts | Ground mode every day, flight as the hard test |

None of these combine a thermal camera, a classifier running on the device, and a radio link that only carries alerts. The satellite work [1] shows that a severe storm has a clear cold signature in IR. The ground cameras [2]–[4] show that a cheap microbolometer can watch clouds all day and that deep learning works on those images. The radiosonde work [8], [9] shows LoRa and custom boards flying inside clouds. Papers [5]–[7] show how to train, shrink and measure a CNN for a board like the Pi, and [10] covers keeping it alive in the cold.

What I'm adding is putting these together in one device that makes the decision itself. The design decisions that came out of the reading:

- a thermal camera instead of a visible one, because it works at night [2], [3]
- an int8 model on the Pi's CPU first, with a Coral only if the measurements say so [6], [7]
- LoRa for alerts and telemetry only, never images [8]
- an insulated box sized with an R_th / C_th model [10]

## References

1. K. Bedka, J. Brunner, R. Dworak, W. Feltz, J. Otkin, and T. Greenwald, "Objective satellite-based detection of overshooting tops using infrared window channel brightness temperature gradients," *J. Appl. Meteorol. Climatol.*, vol. 49, no. 2, pp. 181–202, 2010, doi: 10.1175/2009JAMC2286.1.
2. B. Thurairajah and J. A. Shaw, "Cloud statistics measured with the infrared cloud imager (ICI)," *IEEE Trans. Geosci. Remote Sens.*, vol. 43, no. 9, 2005, doi: 10.1109/TGRS.2005.853716.
3. C. Aebi, J. Gröbner, and N. Kämpfer, "Cloud fraction determined by thermal infrared and visible all-sky cameras," *Atmos. Meas. Tech.*, vol. 11, no. 10, pp. 5549–5563, 2018, doi: 10.5194/amt-11-5549-2018.
4. K. Sommer, W. Kabalan, and R. Brunet, "Infrared radiometric image classification and segmentation of cloud structures using a deep-learning framework from ground-based infrared thermal camera observations," *Atmos. Meas. Tech.*, vol. 18, no. 9, p. 2083, 2025, doi: 10.5194/amt-18-2083-2025.
5. J. Zhang, P. Liu, F. Zhang, and Q. Song, "CloudNet: Ground-based cloud classification with deep convolutional neural network," *Geophys. Res. Lett.*, vol. 45, no. 16, pp. 8665–8672, 2018, doi: 10.1029/2018GL077787.
6. B. Jacob *et al.*, "Quantization and training of neural networks for efficient integer-arithmetic-only inference," in *Proc. IEEE/CVF CVPR*, 2018, pp. 2704–2713, doi: 10.1109/CVPR.2018.00286.
7. S. P. Baller, A. Jindal, M. Chadha, and M. Gerndt, "DeepEdgeBench: Benchmarking deep neural networks on edge devices," in *Proc. IEEE IC2E*, 2021, doi: 10.1109/IC2E52221.2021.00016.
8. S. Abdunabiev, E. Pasero, and D. Tordella, "LoRa based remote expendable radiosonde network for environmental observations," in *Proc. IEEE MetroInd4.0&IoT*, 2023, pp. 78–83, doi: 10.1109/MetroInd4.0IoT57462.2023.10180026.
9. M. E. Paredes Quintanilla *et al.*, "Innovative mini ultralight radioprobes to track Lagrangian turbulence fluctuations within warm clouds: Electronic design," *Sensors*, vol. 21, no. 4, Art. no. 1351, 2021, doi: 10.3390/s21041351.
10. D. R. Isenberg, B. M. Rookaird, J. Weisshaupt, J. Smith, and B. Winterling, "Identifying the thermal parameters and controlling the temperature of a high-altitude balloon payload," in *Proc. 3rd Academic High-Altitude Conf.*, 2012. [Online]. Available: https://iastatedigitalpress.com/ahac/article/id/8314
