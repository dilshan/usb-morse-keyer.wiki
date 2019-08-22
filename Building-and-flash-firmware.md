## Prerequisite

- [MPLAB XC8 compiler](https://www.microchip.com/mplab/compilers)
- [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide)
- [Microchip PICkit 3 or newer version](https://www.microchip.com/Developmenttools/ProductDetails/PG164130)

## Compiling firmware

The firmware of PIC16F886 is developed using free version MPLAB XC8 compiler. This compiler is available to download at [Microchip MPLAB homepage](https://www.microchip.com/mplab/compilers). 

To build the firmware we recommended to use [MPLAB IDE](https://www.microchip.com/mplab/mplab-x-ide). Through MPLAB compilation is straightforward and may not require any additional plugins/configuration changes.

To get platform-specific instructions, refer Microchip [MPLAB X documentation](https://www.microchip.com/mplab/mplab-x-ide).

## Flashing firmware

MPLAB _Integrated Programming Environment_ (IPE) and Microchip PICkit can be used to transfer the compiled firmware into the microcontroller. At this time of writing IPE is a part of MPLAB X IDE and it can install during the MPLAB setup process.

The most straightforward way to transfer the firmware is attached PIC16F886 MCU with PICkit as shown below:





