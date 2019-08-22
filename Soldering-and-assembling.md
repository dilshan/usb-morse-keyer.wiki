Following tools are necessary to assemble the USB Morse keyer PCB:

- Soldering iron with tiny tip (or SMD rework station)
- Solder
- Solder flux
- A couple of tweezers
- Bench magnifying glass or microscope
- Nipper or cutting tool

During soldering try to solder small SMD components first. During the prototype construction, I solder all SMD capacitors and resistors in the first round. After that, solder **U2** (LM324), **U5** (TDA7052A), **U3** (CH340G), and **U4** (L78M05) ICs in order. In next step solder all the transistors. 

While assembling through-hole components make sure to follow the following order to avoid any hassles. 

1. Solder all the ferrite beads.
2. Solder **SK1** - _28-pin IC socket_.
3. Solder **RV2**, **SW4**, **D3**, **D4**, and **D5**.
4. Solder **Y1** - _crystal_. For better results place some _Mylar pad_ or similar insulator in between the crystal and circuit board.
5. Install **J5**, **J7**, and **J9** headers.
6. Install **SW1**, **SW2**, **SW3**, and **RV1**.
7. Solder **J1**, **J3**, and **J8** sockets.
8. Solder all the remaining components into the board except **J2**, **J4**, and **J6**.
10. At last solder **J2**, **J4** and **J6** sockets.
11. [Flash](https://github.com/dilshan/usb-morse-keyer/wiki/Building-and-flash-firmware) _PIC16F886_ MCU and install it into **SK1** IC socket.
12. Install **LCD1** into **J5**.