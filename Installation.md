## Installation Instructions
### 1. Install the Android App
Install the [Scoppy Android app](https://play.google.com/store/apps/details?id=xyz.fhdm.scoppy) from the Play Store.

### 2. Install the Firmware
Push and hold the BOOTSEL button on the Pico, then connect to your computer using a micro USB cable. Release BOOTSEL once the drive RPI-RP2 appears on your computer. Copy the [pico-scoppy-v2.uf2](https://scoppy.fhdm.xyz/downloads/scoppy-pico-v2.uf2) file onto your Pico

The onboard LED should start blinking.

### 3. Connect the Pico to your Phone/Tablet
Attach the small end of the OTG adapter cable/adapter to the USB input of the Android device (do NOT plug it into the USB socket of the Pico!). Uplug the USB cable from your computer (the one used in step 2) and plug it into the other end of the OTG adapter/cable.

Once you open the app and a connection is established between the Pico and the Scoppy app the onboard LED should stop blinking. You may need to tap the 'Run' button in the app if the scope is currently stopped (Scoppy will either be RUNNING or STOPPED. This status is display at the top right of the grid).

### 4. Start Scoppying!
Attach one probe (wire) to GPIO26 of the Pico and the other to ground. This will allow you to measure signals between 0V and 3.3V. Of course the signal voltage should be within the allowed range of the ADC pins of the RP2040. See section 5.2.3 of the RP2040 Datasheet for more information. For Channel 2, attach a probe to GPIO27.

You can also use GPIOs 16 and/or 18 as a signal source by connecting them directly to the ADC pins. A square wave of 1kHz with a duty cycle of 50% is generated on GPIO 16. A square wave of 800Hz with a duty cycle of 20% is generated on GPIO 18.

## Measuring different voltage ranges (optional)
To measure different voltage ranges (eg. -5V to +5V or 0V to 0.1V etc) you will need to add additional circuitry between the probes and the ADC of the Pico to attenuate/amplify the signal and/or provide an appropriate voltage offset (more information and examples will be provided in the near future).

If you decide to add an analog frontend, the Scoppy app needs to be configured so that it will display the correct voltage. You do this by tapping on the Channel badge at the bottom of the screen, tap Settings and then Voltage ranges. Repeat this for each channel. Support for multiple voltage ranges is coming soon.