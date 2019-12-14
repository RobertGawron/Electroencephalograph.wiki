## Requirements
* 8 channels ECG

## Assumptions:
* made on 10cm x 10cm two layer PCB, this price is not included
* price of microcontroller is not included
* price of ECG electrode connectors is not included
* price of galvanic isolation is not included
 
## Scenario #1: using dedicated chip for ECG
* [ADS1298IPAG](https://www.mouser.fr/ProductDetail/Texas-Instruments/ADS1298IPAG?qs=sGAEpiMZZMsZtvfwwjgKgb7FgsjnOGi%2F) (8 channels) was selected due to the fact that it's not in BGA package
* only ADS1298IPAG is needed
* **Cost 9 euro per channel, 35 euro total.**

## Scenario #2: using instrumentation amplifier + analog amplifiers and active filters + low resolution DAC (build in processor) 
* [instrumentation amplifier](https://www.mouser.fr/Analog-Devices-Inc/Semiconductors/Amplifier-ICs/Instrumentation-Amplifiers/AD620-Series/_/N-4fs16?P=1yygvtmZ1yyh4l4) 10 euro, low noise active filters and amplifiers 5 euro
* **Cost 15 euro per channel, 120 euro total.**

## Scenario #3: high resolution amplifier, no analog amplifier instrumentation amplifier
* [instrumentation amplifier](https://www.mouser.fr/Analog-Devices-Inc/Semiconductors/Amplifier-ICs/Instrumentation-Amplifiers/AD620-Series/_/N-4fs16?P=1yygvtmZ1yyh4l4) 10 euro, [16 bits 100kS/s DAC common for all channels](https://www.mouser.fr/ProductDetail/Analog-Devices/LTC1859IGPBF?qs=sGAEpiMZZMvTvDTV69d2QmBn0BVuX5FEhFlYeMwq0UI%3D) 30 euro
* **Cost 15 euro per channel, 120 euro total.**