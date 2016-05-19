# Preface and warning

Lasers are dangerous. Class 4 lasers are especially dangerous. Be sure to complete the laser safety training prior to using the two photon microscope, and adhere to all safety protocols.

A few components of the two photon microscope are fragile, and care must be used to avoid damaging the components. Specifically, the photomultiplier tubes, when active, are extremely light sensitive. Be sure to only activate them once the lights are off and the enclosure is closed.

# Components

Below are relevant components that will be referred to throughout the instructions:

![Laser control](https://github.com/gardner-lab/lab-operations/blob/master/images/laser.jpg)

![Front of rack](https://github.com/gardner-lab/lab-operations/blob/master/images/front.png)

![Back of rack](https://github.com/gardner-lab/lab-operations/blob/master/images/back.png)

# Powering on

1. Open the nitrogen tank. The nitrogen flow should be halfway (5) on the Spectra-Physics Model 3910 box.
2. Power on the laser (by holding the white "laser power" button until "laser emission" flashes). Be sure to place the laser in use sign on the door.
3. Slowly increase the laser power, by about 1W every 5-10 minutes until it reaches 5W.
4. The National Instruments PXI box should already be on. If not, turn it on.
5. Power on the the Sutter resonant controller, the Sutter manipulator controller, the Thorlabs shutter control, the Conoptics beam controller, the Thorlabs piezo controller, the Hamamatsu power supply (the yellow button **must** be off before powering on), and the two-photon mirror controller.
6. Power on the computer. Be sure the NI box is on before the computer and remains on the whole time the computer is on. It will not be recognized if powered on after the computer.

(More detail needed.)

*In progress.*

# Usage

*In progress.*

# Powering off

*Add more detail about electronics.*

1. Close the main laser shutter.
1. Power off the computer. Be sure it fully shuts down before continuing.
2. Power off the Sutter resonant controller, the Sutter manipulator controller, the Thorlabs shutter control, the Conoptics beam controller, the Thor labs piezo controller and the Hamamatsu power supply (ensure the yellow button is off before powering off). The the National Instruments PXI box can remain on.
3. Slowly turn down the laser power to 0.2 watts. Once the laser power reaches this power level, press the power button to turn off the laser. Remember to remove the laser warning sign from the door.
4. Close the nitrogen tank using the tank value and the small black value coming out of the regulator.
5. If you used a water objective, drying the water objective by moving lens paper over the objective slowly. Do not push the paper directly against the objective, but instead hold it taut across the tip of the objective. Do not reuse the same portion of the paper multiple times.