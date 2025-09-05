# Automated-Sensor-Based-Home-Assistant
This project presents an automated home assistant circuit using an LDR sensor to control three appliances: a morning light-sensitive alarm, a fan system, and a darkness-sensitive night lamp. It demonstrates a low-cost, energy-efficient approach to smart home automation.
## Project Overview 
The sensor used in this circuit is a Light Dependent Resistor (LDR), or photoresistor, which is a light-sensitive component whose resistance decreases with increasing light intensity. To construct a more functional circuit, we have used a transistor. For a transistor to turn on and allow current to flow from collector to emitter, the voltage at the base should be above a certain threshold voltage. 

We used a resistor in series with the LDR (basically a voltage divider) to convert the change in resistance of the LDR to change in voltage. This change in voltage at the common point between LDR and resistor is used to trigger the transistor by connecting it to the base of the transistor.

Working Principle of the Light-Activated Buzzer and Motor : (to replicate a morning alarm system and fan system)
In the light sensitive circuit, when the brightness of the light increases, the LDR’s resistance reduces and so the voltage at the base of the transistor increases (as the voltage drop across the LDR towards the positive side decreases). Once this voltage increases above the required threshold voltage at the base, the buzzer/motor (load) turns on. In order to add adjustable sensitivity [to add an on and off system] we can replace the series resistance with a 1k ohm variable resistance.

Working Principle of the Darkness-Activated LED : (to replicate an automatic night lamp)
In the dark sensitive circuit, the LDR’s resistance decreases with the increase in the intensity of the light. So the voltage at the base of the transistor increases when the brightness of the light decreases, and once it gets past the minimum threshold voltage required at the base of the transistor, it turns on the LED. 

The resistance values have been selected to determine the sensitivity of the circuit : (1k ohm variable resistor/10k ohm fixed resistor in series with the LDR and the 220 ohm resistor in parallel with the load) 
In bright light : the resistance of the LDR drops and there is a higher voltage across the 1k ohm/10k ohm resistor. 
In low light : the resistance of the LDR increases, shifting more voltage across the LDR. 
Effect of adding the 220 ohm resistor in parallel with the load : this causes the load to only work under very specific voltage changes, in this case, requiring direct light on the LDR in order for the circuit to function.
