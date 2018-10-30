# Ordering the PCB

Upload the [Gerbers](https://github.com/sotakan/RPi-Incubator/tree/master/Gerbers) to your favorite PCB manufacturing service. If you don't have one, I personally recommend [JLCPCB](https://jlcpcb.com) because it's cheap and it works.

Here are parameters needed to order: `Layers: 2` Dimensions: `Hat: 80mm*66mm` `Heater mount: 100mm*100mm` `Thickness: 1.6` `Surface Finish: HASL-Lead Free (ROHS)` `Material: FR4`

# Ordering the components

### Hat PCB
Number/Name | Component
--- | ---
S1,S2 | 6mm Tactile Button
J2,J3,J4 | 3.5mm Screw Terminal
D1,D2 | Your choice of 0603(1608) size LED
D3,D4 | No.
D5 | Schottky diodes
R1,R2 | No.
R3,R4 | Pick a 0603(1608) size resistor that suits your LED.
C1,C2 | No.
RPi Connector | 40 pin (20*2) Stackable pinheader
I2C Connectors | 20 (4*5) Pinheaders
DRV8835 Connectors | 7 Female pinheader * 2
DRV8835 | [Pololu DRV8835 Breakout](https://www.pololu.com/product/2135)
DC Jack | Get the 3 legged one

### Heater PCB

Number/Name | Component
--- | ---
R3-R5 | 10W Cement Resistor
J1 | 2.54mm Screw Terminal

### Misc.

Number/Name | Component
--- | ---
BME280 | Order your choice of BME280 Breadouts.
16x2 LCD | Order your choice of I2C enabled 16x2 LCD.
Cables | Get some Female-Female Jumper Cables.
Cables (AWG12 or below) | To connect the main pcb and the heaters.
Raspberry Pi 0 | And needed components to operate it.
M2.5 Screws  | Longer than 20mm for maximum results. Also order deez nuts to secure it too.
9V 6A DC Power Supply | [This](https://youtu.be/Hq2SlCja3zo)

# Assembly

1. Solder all components on the boards using a lead free solder, and connect all components now. ( the GND side goes up for the DRV8835 Breakout)

2. Flash the latest [Raspbian Image](https://www.raspberrypi.org/downloads/raspbian/) to your micro SD card using your [favorite image flasher](https://etcher.io). And add a blank file called `ssh` to the `boot` partition if you wish to use it headless.

2.5 Check [ce8006335f9d509b2710fb64b2bbbf79b814cba9](https://github.com/sotakan/RPi-Incubator/commit/ce8006335f9d509b2710fb64b2bbbf79b814cba9#diff-da640c921a3291b2d021a89fcea53e61) out

3. Power up the RPi with the hat on fully assembled, and run the [installer.sh](https://github.com/sotakan/RPi-Incubator/blob/master/installer.sh) script.

4. Add 'exec.sh' to your crontab to at '@reboot'