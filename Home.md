## Acronyms
* CM: Compute Module
* BBQ10KB: BlackBerry Q10 Keyboard

## Overview
This is a pocket device which fits a compute module and mini PCIe module. The compute module it's designed around is the Raspberry Pi Compute Module 5 Lite. The non-Lite module could be used, but you would lose the ability to use an SD card. This CM has a maximum of 8 GB of RAM, and a pretty powerful processor, which is well-supported with Linux thanks to the work of the Pi community.

The mini PCIe slot can be used for a modem like the EC25, which has GPS and 4G LTE support. I was also thinking of trying a LoRa radio or Iridium satellite module, they would probably work.

The BlackBerry Q10 Keyboard is driven with an ATmega16u. It also monitors the volume buttons.

The card tray allows you to use an SD card and a SIM card.

The magnetometer is supported by the Linux kernel and is precise enough to be used as a compass.

The Battery Management is done with a charging chip that maxes out at 3A and a gauge that estimates battery capacity and health.

## Parts and their datasheets:
- [Raspberry Pi Compute Module 5](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf)
- [TL040HDS20CT 4 inch Display](https://www.adafruit.com/product/5794)
- [Atmega16U4](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf)
- [BQ24295 Charging IC](https://www.ti.com/lit/ds/symlink/bq24295.pdf?ts=1740411193689&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FBQ24295)
- [BQ27426 Battery Gauge](https://www.ti.com/lit/gpn/bq27426)
- [FUSB302B-D USB-C controller](https://www.onsemi.com/pdf/datasheet/fusb302b-d.pdf)
- [LIS2MDL Magnetometer](https://www.st.com/en/mems-and-sensors/lis2mdl.html)
- [MT3608L Step-Up converter](https://www.lcsc.com/datasheet/lcsc_datasheet_2201121530_XI-AN-Aerosemi-Tech-MT3608L_C2932326.pdf)
- [TPS61169 Backlight driver](https://www.ti.com/product/TPS61169?dcmp=dsproject&hqs=#tech-docs)
- [TPS63805 Buck-Boost converter](https://www.ti.com/product/TPS63805?dcmp=dsproject&hqs=#tech-docs)

## FUSB302B-D (USB-C) 
It is connected over I2C to the CM, and monitors the USB-C CC lines, this is primarily used to change the USB-C mode from device to host, depending on the situation.

## LIS2MDL Magnetometer
* 3 axis magnetometer
* 50 Gauss sensitivity
* Support in the Linux kernel.

#Antennas
There is an SMA female connector on the top side of the device. This improves reception compared to an internal antenna, and allows the user to choose a different antenna, depending on the use case.

## License
All of the Hardware is licensed under CERN-OHL-S. This includes the PCB and the case. This Documentation is licensed under CC BY 4.0.

