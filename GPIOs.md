### Pico GPIOs



| GPIO | Input/Ouput | Summary | Description |
| --- | --- | --- | --- |
| 0 & 1 | Output              | UART TX & RX      | Some diagnostic information is written to the UART including error messages if scoppy enounters an unrecoverable error |
| 3 & 4 | Input - pulled down | CH1 Voltage Range | Currently selected voltage range for channel 1 |
| 6 & 7 | Input - pulled down | CH2 Voltage Range | Currently selected voltage range for channel 2 |
| 16    | Output              | Test signal       | PWM 1kHz 50% duty cycle - can be connected directly to either of the ADC inputs
| 18    | Output              | Test signal       | PWM 800Hz 20% duty cycle - can be connected directoy to either of the ADC inputs
| 26    | Input               | CH1 ADC input         | Connect the +ve output of your analog frontend (or signal source) here. Connect the ground of the analog frontend (or signal source) to GND.
| 27    | Input               | CH2 ADC input         | Connect the +ve output of your analog frontend (or signal source) here. Connect the ground of the analog frontend (or signal source) to GND.
