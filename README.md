# The RIFF120 mk2 DIY 3D printer medium and tall version
![170](riff120_170.png)
![250](riff240.png)

>[!NOTE]
>This is just a heads up about the mk2, some details might still change


## About the design and components in my own build:

- Max printable area 120x120x170 or 240mm, (X restricted by toolhead width)
- 2020 extrusions 
- Radxa Rock 3C SBC (use any SBC with 3-4 USB ports)
- SKR Pico
- SKR 1.4 (just for the display, you can use the Pico for dual Z when using the SHT36 V3 for the extruder).
- Waveshare SN65HVD230 CAN Board (for the Pico)
- SHT36 V3 toolboard with CAN bus
- MGN 12H rails/carriage X
- 10mm rods and bearings on Y 
- 8mm rods and bearings on Z 
- Corexy
- Klipper firmware 
- Dual z steppermotors
- Sensorless homing on X and Y 
- Dragonburner with Sherpa micro
- Low budget CPAP solution with 2 x 5015 fans 
- 1 x 10A 24V slim power supply
- 1 x buckconverter for 5V
- 1 x HP server PSU 12V (heat bed + chamber heater)
- Chamber heater module 12V and 70W

![CAD](cad120.jpg)

### Cutting extrusions, tentative!

- 4x2020 380mm (or 450mm for tall version) for Z 
- 4x2020 245mm for Y
- 4x2020 260mm for X
- 1x2020 212mm for X axis MGN rail
- 2x2020 (or 1515) 245mm for y rodsupport 




>[!TIP]
>Check the frame for squareness and adjust/correct  as needed.
>Mount the 2 z-motor mounts with M5 10mm bolts. The motor mounts makes the frame more rigid. Check the frame again for squareness.

# Credits/sources for remixes
https://github.com/VoronDesign/Voron-Trident
https://github.com/clee/VoronBFI
https://github.com/chirpy2605/voron/tree/main/V0/Dragon_Burner
