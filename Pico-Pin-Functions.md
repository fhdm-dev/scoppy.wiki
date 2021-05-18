* GPIO 0 & 1 (output) - UART TX & RX - Some diagnostic information is written to the UART including error messages if scoppy enounters an unrecoverable error
* GPIO 3 & 4 (input - pulled down) - Currently selected voltage range for channel 1
* GPIO 6 & 7 (input - pulled down) - Currently selected voltage range for channel 2
* GPIO 16 (output) - Test signal - PWM 1kHz 50% duty cycle - can be connected directly to either of the ADC inputs
* GPIO 18 (output) - Test signal - PWM 800Hz 20% duty cycle - can be connected directoy to either of the ADC inputs
* GPIO 26 (input) - Input for channel 1. Connect the +ve output of your analog frontend (or signal source) here. Connect the ground of the analog frontend (or signal source) to GND.
* GPIO 27 (input) - Input for channel 2. Connect the +ve output of your analog frontend (or signal source) here. Connect the ground of the analog frontend (or signal source) to GND.