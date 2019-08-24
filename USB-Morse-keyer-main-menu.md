The "system settings" menu in the USB Morse Keyer is used to change the configuration settings of the system. This menu is accessible from the idle state by pressing the "_CONTROL/MODE_" (**SW1**) switch. 

The system settings menu is layout in the following order:

[[images/usb-auto-morse-keyer-menu.png]]

By turning the "_CONTROL/MODE_" (**SW1**) switch, the user can navigate over the sub-menu options in the following sequence:

_Input mode_ → _Keyer type_ → _Morse speed_ → _Speaker out_ → _Send in loop_ → _Keying type_ → _Exit_

Each of the above sub-menu options can accessible by pressing the "_CONTROL/MODE_" (**SW1**) switch in the relevant section.

To close the "settings menu" navigate to "_Exit_" sub-option and press the "_CONTROL/MODE_" (**SW1**) switch.

# Input mode

In this option, the user can specify the default input method of the auto keyer. There are two input modes are available for auto keyer:

* _Keyer_: Input is captured from Morse keyer attached to **J1** socket. 
* _Host terminal_: Input is captured from the USB port.

# Keyer type

This option is used to specify the type of Morse keyer.

* _Morse key_: Use this option if a straight key is attached to the **J1** socket.
* _Morse paddle_: Use this option if iambic paddle key is used as input keyer. 

# Morse speed

Specify default Morse speed. Once configured, this value is used by the system to capture the Morse inputs and also to release output. Three-speed options are available with current firmware, such as 5 WPM, 10 WPM, and 15 WPM.

# Speaker out

Use this option to activate or deactivate AF output from auto keyer. 

# Send in loop

This option is used when sending Morse code using a memory manager. If this option is activated, the memory manager transmits Morse code in a continues loop, otherwise, it sends a pre-recorded message only once.

# Keying type

Keying type option represents the method auto keyer is used to send Morse codes. There are 3 keying options are available with current firmware release:

* _Tone_: Send Morse code as an audio signal.
* _PTT_: Send Morse code using a PTT key.
* _PTT+Tone_: Send Mose code using a PTT key and audio channel. 