_Extended push-to-talk_ output can use to get multiple PTT interfacing options from the auto keyer. This header is located at the bottom of the PCB and designated as **J7**.

[[images/morse-keyer-ptt-header.jpg]]

This section of the documentation describes a few common interfacing options possible with this terminal. 

# Header pinouts

[[images/usb-auto-morse-keyer-ptt-out.svg]]

1. **+12V** : DC output terminal. The output voltage of this pin is _related to supply voltage_. 
2. **+5V** : Regulated +5V DC output. With the provided PCB layout, the maximum allowed load for this pin is less than 200mA.
3. **PTT-OC-OUT** : Open collector output terminal. This pin is directly compatible with a wide range of PTT interfaces. This terminal is also accessible through  J6 jack socket.
4. **PTT-OUT** : PTT control output from the PIC16F886 MCU. This terminal is provided to interface with external PTT control logic circuits and it provides 5V logic level output. 
5. **GND** : Ground.

# Electromechanical relay interface

This interface circuit is suitable for control of high voltage systems. Also, this method provides complete isolation between the transmitting apparatus and auto keyer.  

[[images/usb-auto-morse-keyer-relay.svg]]

For K1 use high profile 12V relay. 