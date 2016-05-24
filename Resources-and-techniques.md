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
    * The **Gamry potentiostat** allows measuring the electrochemical impedance spectrum (EIS), cyclic voltammetry (CV) and other measurements required in characterization of recording and stimulating electrodes. The Gamry is also used to coat electrodes with iridium oxide (IrOx).
    * The **Nano-Z** allows measuring the (complex) impedance of an array of electrodes simultaneously.
* Electrophysiology
    * **Intan evaluation board and amplifiers**: Intan technologies' (http://intantech.com/) evaluation system is used for recording electrophysiology data together with external digital and analog signals (mostly microphone). 
    * **Tucker-Davis Technologies (TDT) amplifiers**: These DSPs have a custom programming language that actually turns out to be simple and robust, and a Matlab USB interface that is a little buggy (see Ben's "plexme" stimulation-response suite for a trivial example of TDT-Matlab data acquisition with almost no processing).  Jeff has used them extensively for sound processing and syllable detection.  During stimulation experiments, Ben found that they are much better than the Intan amplifiers at settling to baseline quickly and consistently, allowing measurements of neural response a couple of milliseconds after a pulse rather than as much as 5-8 milliseconds.  But for pure recording experiments, they may be overkill, are more expensive than the Intan amps, somewhat finnicky to work with, and their headstages are a little heavier than Intan's--the lightest are around 1g, vs. 0.75g, for 16-channel ones.


* Song clustering

  Install following packages from https://github.com/jmarkow
  * ephys
  * markolab
  * zftftb
  * robofinch

  Add everything to matlab path (startup.m?  or with pathtool etc.)

  The entry point is zftftb_song_clust.m

  * Choose to show wav files, and select one.
  * Create a new project.  In fact, delete syllable_data/ and *_MANUALCLUST/ if they exist
  * Scroll around until you find a song.  Ask someone what a song looks like.
  * Double-clicking selects the song rectangle
  * Continue.
  * Eventually it will ask you to cluster stuff.  Ask someone what the correct cluster looks like!
  * Tell the cluster-chooser interface that you just defined cluster 2.  Given the standard matlab plot colours, I am guessing it'll be red.  If it's blue, then it's probably cluster 1.
  * Press <enter> to be done with the point selection
  * Let it run.
  * Pray.

 