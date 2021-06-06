> Note. I am just an electronics hobbyist so I can't give any guarantees as to the accuracy of the information given below. If you have suggestions for improvements or would like to share your own designs for a Scoppy analog front end help please head to the [Scoppy forum](https://github.com/fhdm-dev/scoppy/discussions).
 
    

To keep things simple for this first front end design, we’ll support a single input voltage range of approximately -6V to +6V.

By ‘input voltage range’ I mean that applying the minimum voltage in the range (eg. -6V) to the input of the frontend will result in a voltage of 0V at the ADC pin of the Pico. Applying the maximum voltage in the range (eg. 6V) will result in a voltage of 3.3V at the ADC pin of the Pico.

Given that the voltage range of the Pico ADC pins is 0V to 3.3V, our frontend will need to attenuate the input signal to a range of 3.3V and shift the voltage level up so that the lowest input voltage (-6V) will become 0V.

An easy way to do this is with an op-amp in a summing configuration. This is achieved using a voltage divider in front of the non-inverting input. One end will be our signal to measure (Vin1) and the other will be a reference voltage (Vref). The reference voltage will have the effect of level shifting the output voltage to the level expected by the Pico.

The op-amp used for this design is the LM358. I chose this because it is super cheap, has two op-amps in the one package and will work with a single supply of 5V.

### Schematic

![Schematic](https://github.com/fhdm-dev/scoppy/raw/main/images/frontend1/lm358-summing-single-range-unity-gain-5v8-1.png)

### Discussion
First we need to select values for the input resistors Rin1 and Rin2 so that the correct gain is applied to the input signal.

Calculate the required gain of the voltage divider by dividing 3.3 (the Pico’s voltage range) by the input voltage range (12V for this design). We end up with a value of 0.275.
Select values for Rin1 and Rin2 such that Rin2/(Rin1 + Rin2) is similar to the required gain. Values in the E12 series that would work are 680k and 270k. The gain using these values will be 0.28. Note. High resistor values are used so that the input impedance of our frontend is high.

Now calculate the required value of Vref. The formula for calculating this is:
Vref = Vinmin / (1 - 1/gain)
Where Vinmin is the minimum value of the input voltage range.

So for our design this is -6V / (1 - (1 / 0.284)) = 2.38V
Note that we use 0.284 rather than 0.275 as the gain value as this will be closer to the actual gain of the voltage divider. With a gain of 0.284 the input voltage range will be -5.8V to +5.8V. If you want to be more precise you can of course measure the actual values of the resistors. 

Using the above values for the voltage divider and Vref, an input voltage of -5.8V will become 0V at the non-inverting input of the op-amp and an input voltage of 5.8V will be 3.3V. This voltage range is exactly the range of the Pico ADC and so the op-amp can be wired up in a unity gain configuration.

A current limiting resistor is added to the output of the op-amp to protect the Pico in case the op-amp output goes above 3.3V (in which case current will leak through the ESD diodes of the Pico). This shouldn’t happen if we keep our input voltage below 5.8V.

The 2nd of the LM358 op-amps will be used to help generate Vref. A resistor divider from 5+ to GND is used to create a voltage as close as possible to our desired Vref of 2.38V. Note: If Vref isn’t exactly 2.38V it doesn't really matter. It just means that the input voltage range won’t be centred around 0. For this design we’ll use 110k (100k and 10k in series) for Rvref1 and 100k for Rvref2.

### Construction
Assemble the circuit as per the schematic but don’t connect it to the ADC or 5V supply of your Pico yet.

![Assembled on Breadboard](https://github.com/fhdm-dev/scoppy/raw/main/images/frontend1/bb1.png)

(Optional smoke test).
At this point I like to do a sanity check without a Pico connected at all. For this you’ll need a 5V supply (eg. a wall wart).
Connect the V+ pin of the LM358 to 5V and V- to GND of the supply. 
Measure Vref - it should be somewhere close to 2.38V (depending on how close the supply is to 5V).
Now to measure some input voltages. Connect a voltage source (between -5.8V and +5.8V) to Vin1 and Vin2 of the frontend. Check that the voltage at the output of the op-amp (ie. the one that will eventually be connected to the ADC pin of the Pico) is close to what you would expect. Eg. a 0V source should output about 1.65V, a 5.8V source should be close to 3.3V, a 2V source should be somewhere in between. Don’t be too fussy, we’re just checking that everything is wired up properly.

Now we’re ready to connect the Pico. Connect the VSys pin of the Pico to V+ of the op-amp. Connect GND to the V- pin. Connect the output of the op-amp to the first ADC pin of the Pico (GPIO 26). Now plug your OTG (on-the-go) cable/adapter into your Android device. Connect the other end to the Pico using a standard USB cable (USB-A to USB Micro). The LED on the Pico should light up and then start blinking about once per second.

### Configure the voltage range in the Scoppy app
Open the Scoppy app and Android should ask your permission to connect to the Pico (you might have to tap the Run button). 
Now connect the two Vin inputs of the frontend to a voltage source somewhere between -5.8V and 5.8V. You should see a horizontal trace on the screen. You’ll notice that the trace is at the wrong voltage. E.g. An input voltage of 0V will be displayed at 1.65V instead of 0V. This is because the Scoppy app thinks the input voltage range is still 0V to 3.3V rather than our -5.8V to +5.8V. To fix this, tap the Ch 1 badge at the bottom of the screen. A menu should be displayed. Tap Settings and then Voltage Ranges. Change the first range so that the min is -5.8V and max is 5.8V. Tap OK and Scoppy should now show the trace at approximately the correct voltage level.

![Changing the voltage range setting](https://github.com/fhdm-dev/scoppy/raw/main/images/frontend1/voltage-range.png)

The above procedure for determining the resistor values should work for any voltage range with a magnitude of more than 3.3V. For anything smaller than that we'll need to modify the design so that the incoming signal is amplified.





