## Prerequisites

- [_MPLAB XC8 compiler_](https://www.microchip.com/mplab/compilers)
- [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide)
- [Microchip PICkit 3 or newer version](https://www.microchip.com/Developmenttools/ProductDetails/PG164130)

## Compiling firmware

**Compiling firmware is an optional step.** This step is necessary only if the provided source code is modified or updated. If you plan to use compiled binary file which is available in the [release section](https://github.com/dilshan/usb-morse-keyer/releases) of this project site, then this "compilation" step is **not needed** to perform.

The firmware of PIC16F886 is developed using free version _MPLAB XC8_ compiler. This compiler is available to download at [Microchip MPLAB homepage](https://www.microchip.com/mplab/compilers). 

To build the firmware we recommended to use [MPLAB IDE](https://www.microchip.com/mplab/mplab-x-ide). Through _MPLAB_ compilation is straightforward and may not require any additional plugins/configuration changes.

To get platform-specific instructions, refer Microchip [MPLAB X documentation](https://www.microchip.com/mplab/mplab-x-ide).

## Flashing firmware

MPLAB _Integrated Programming Environment_ (IPE) and _Microchip PICkit_ can be used to transfer the compiled firmware into the microcontroller. At this time of writing _IPE_ is a part of _MPLAB X IDE_ and it can install during the _MPLAB_ setup process.

The most straightforward way to transfer the firmware is attached PIC16F886 MCU with _PICkit_ as shown below:

[[images/mplab-pickit3-connection-16f886.svg]]

Above illustrated assembly needs to drive with +5V power source. The most suggested power source is USB +5V output from PC or through mobile phone charging adapter. 

IPE appears with an uncomplicated UI, and the [programming process is straightforward](https://www.youtube.com/watch?v=GLjbOkDdG6w). For more details refer to the [IPE documentation](https://www.microchip.com/mplab/mplab-integrated-programming-environment).


