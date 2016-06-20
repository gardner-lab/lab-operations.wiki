These are the resources available in daily operations and a list of useful available techniques:

## Resources here at BU
* **Machine shops:**
    * **Biology department machine shop** is at the basement of 3 Cummington mall. This is a small place but well equipped. As department affiliates we pay for materials but not for work. It's possible to design manufacturing projects, ask for holes to be drilled and get advices and sometimes exactly the screw you are looking for. 
    * **Physics department machine emporium** is at the basement of 5 Cummington mall. 
* **Electronics design**: BU has an electronics design facility (http://edf.bu.edu/). 
* Microscopes
* Our **3D printer** lives on the 7th floor

## Useful lab techniques
* Cellular level assays
    * Staining 
    * Viruses
    * Transgenic animals
* Imaging
* Electrochemical testing
    * The **Gamry potentiostat** allows measuring the electrochemical impedance spectrum (EIS), cyclic voltammetry (CV) and other measurements required in characterization of recording and stimulating electrodes. The Gamry is also used to coat electrodes with iridium oxide (IrOx) to increase the electrode's charge-injection capacity or coat carbon fibers and bonding pads with indium for low-temperature and soft bonding.
    * The **Nano-Z** allows measuring the (complex) impedance of an array of electrodes simultaneously.
    * The **Intan RHD 2000** includes a function to allow measuring the impedance of an electrode array simultaneously.
* Electrophysiology
    * **Intan evaluation board and amplifiers**: Intan technologies' (http://intantech.com/) evaluation system is used for recording electrophysiology data together with external digital and analog signals (mostly microphone). 
    * **Tucker-Davis Technologies (TDT) amplifiers**: These DSPs have a custom programming language that actually turns out to be simple and robust, and a Matlab USB interface that is a little buggy (see Ben's "plexme" stimulation-response suite for a trivial example of TDT-Matlab data acquisition with almost no processing).  Jeff has used them extensively for sound processing and syllable detection.  During stimulation experiments, Ben found that they are much better than the Intan amplifiers at settling to baseline quickly and consistently, allowing measurements of neural response a couple of milliseconds after a pulse rather than as much as 5-8 milliseconds.  But for pure recording experiments, they may be overkill, are more expensive than the Intan amps, somewhat finnicky to work with, and their headstages are a little heavier than Intan's--the lightest are around 1g, vs. 0.75g, for 16-channel ones.


* Song clustering

  Install following package from https://github.com/jmarkow
  * zftftb

  Look in https://github.com/jmarkow/zftftb/blob/master/docs/installation.rst for installation instructions -- zftftb_install.m will pull in the rest of what's needed.

  * Jeff made a great tutorial: https://github.com/jmarkow/zftftb/blob/master/docs/usage.rst

### Using the 7th floor soldering iron

![the soldering iron](./images/how_to_use_the_soldering_iron.jpg) 

Above: the soldering iron. To turn this soldering iron on, flip on the switch in the back,
then you must hold your fingers on both buttons circled in orange. Pressing each
individually after the soldering iron has been turned on will change the set temperature
to the value depicted to the right of the button.

