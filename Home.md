# Welcome to the zPocket wiki!

## Description
This is a pocket device which fits a compute module and mini PCIe module. The compute module it's designed around is the Raspberry Pi Compute Module 5 Lite. The non-Lite module could be used, but you would lose the ability to use an SD card. This CM has a maximum of 8 GB of RAM, and a pretty powerful processor, which is well-supported with Linux thanks to the work of the Pi community.

The mini PCIe slot can be used for a modem like the EC25, which has GPS and 4G LTE support. I was also thinking of trying a LoRa radio or Iridium satellite module, they would probably work.

The BlackBerry Q10 Keyboard is driven with an ATmega32u. It also monitors the volume buttons.

The card tray allows you to use an SD card and a SIM card.

The magnetometer is supported by the Linux kernel and is precise enough to be used as a compass.

The Battery Management is done with a charging chip that maxes out at 3A and a gauge that estimates battery capacity and health.