# Preface and warning

Lasers are dangerous. Class 4 lasers are especially dangerous. Be sure to complete the laser safety training prior to using the two photon microscope, and adhere to all safety protocols.

A few components of the two photon microscope are fragile, and care must be used to avoid damaging the components. Specifically, the photomultiplier tubes, when active, are extremely light sensitive. Be sure to only activate them once the lights are off and the enclosure is closed.

# Components

Below are relevant components that will be referred to throughout the instructions:

## Laser control

![Laser control](https://github.com/gardner-lab/lab-operations/blob/master/images/two-photon/laser.jpg)

## Front of rack

![Front of rack](https://github.com/gardner-lab/lab-operations/blob/master/images/two-photon/front.png)

## Back of rack

![Back of rack](https://github.com/gardner-lab/lab-operations/blob/master/images/two-photon/back.png)

# Powering on

1. Open the nitrogen tank. The nitrogen flow should be halfway (5) on the Spectra-Physics Model 3910 box.
2. Power on the laser (by holding the white "laser power" button until "laser emission" flashes). Be sure to place the laser in use sign on the door.
3. Slowly increase the laser power, by about 1W every 5-10 minutes until it reaches 5W.
4. The National Instruments PXI box should already be on. If not, turn it on.
5. Power on the the Sutter resonant controller, the Sutter manipulator controller, the Thorlabs shutter control, the Conoptics beam controller, the Thorlabs piezo controller, the Hamamatsu power supply (the yellow button **must** be off before powering on), and the two-photon mirror controller.
6. Power on the computer. Be sure the NI box is on before the computer and remains on the whole time the computer is on. It will not be recognized if powered on after the computer.
7. Open the main laser shutter (put on your eye protection before this step). From the laser controller, click the button that corresponds with setup and use the up / down buttons to toggle the shutter open.
8. Mode lock the laser. *(TODO: add more details)*
9. Once the computer has booted, open Matlab and type `scanimage` to launch the two photon software.

*In progress.*

# Usage

1. If the "Shutter Enabled" light on the Thorlabs shutter control is illuminated, disable the secondary shutter by clicking the button labeled "enable" on the Thorlabs shutter control until the "Shutter Enabled" light turns off.
2. Switch the two-photon mirror control to the "WF" mode, and turn on the fluorescence light source.
3. Select an appropriate filter cube and use the eyepieces to find and focus on the sample.
4. Turn off the fluorescence light source and switch the two-photon mirror control to the "2P" mode.
5. Close the curtain or enclosure.
6. Enable the secondary shutter by clicking the button labeled "enable" on the Thorlabs shutter control. This allows `scanimage` to control the shutter.

*In progress.*

# Powering off

1. Close the main laser shutter.
1. Power off the computer. Be sure it fully shuts down before continuing.
2. Power off the Sutter resonant controller, the Sutter manipulator controller, the Thorlabs shutter control, the Conoptics beam controller, the Thor labs piezo controller and the Hamamatsu power supply (ensure the yellow button is off before powering off). The the National Instruments PXI box can remain on.
3. Slowly turn down the laser power to 0.2 watts. Once the laser power reaches this power level, press the power button to turn off the laser. Remember to remove the laser warning sign from the door.
4. Close the nitrogen tank using the tank value and the small black value coming out of the regulator.
5. If you used a water objective, drying the water objective by moving lens paper over the objective slowly. Do not push the paper directly against the objective, but instead hold it taut across the tip of the objective. Do not reuse the same portion of the paper multiple times.

# Imaging options

Currently, we have a 20x water-immersion objective to use for imaging.