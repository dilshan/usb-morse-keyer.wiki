This section describes the functionality of all the switches, jumpers and connectors of the USB Morse keyer PCB.

# Top-side of the PCB

[[images/usb-auto-morse-keyer-top.svg]]

1. **J1** - _KEY-IN_ : Attach either straight key or iambic paddle using 6.35mm TRS Jack as follows:

[[images/keyer-input.svg]]

If this unit is intended to use with straight key connect it's two terminals to **COM** and **S**. For lambic paddles connect ground terminal to **COM**, _DIT_ terminal to **S** and, _DAH_ to **T**. 

To avoid interferences, use a shielded cable between the keyer and unit. 

2. **J2** - _AF-OUT_ : Low power audio output. This output can be used with transceiver's _MIC-IN_ or _LINE-IN_. This terminal provides constant output amplitude with independent from (**RV1**) _VOLUME_ control.

3. **J3** - _USB_ : Use this socket to connect auto keyer with PC / host terminal. 

4. **J4** - _SPK-OUT_ : Use this socket to attach external speaker into auto keyer.

5. **J6** - _PTT-CON_ : Push-to-talk control output. Open collector output to control PTT relay or logic circuit.

6. **J8** - _DC-IN_ : Power supply input. Provide 7V to 16V regulated DC voltage. The most recommended working voltage is 9V.

7. **SW1** - _CONTROL/MODE_ : Rotary encoder for menu selections. In idle mode press this control to open the "system settings" menu.

8. **SW2** - _PTT_ : Manual override switch for push-to-talk. Use this switch to control push-to-talk output (**J6**) manually.

9. **SW3** - _MEMORY_ : Function key for "memory manager" related operations. In idle mode press this button to open the "memory manager" menu.

10. **RV1** - _VOLUME_ : Output volume control.

11. **D1** - _OUTPUT_ : Morse code output indicator.

12. **D2** - _PTT_ : push-to-talk status indicator.

# Bottom-side of the PCB

[[images/usb-auto-morse-keyer-bottom.svg]]

