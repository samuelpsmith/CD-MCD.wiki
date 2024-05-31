# MCD SOP

### SAFETY:
- Warning. Strong magnet. Can be harmful to pacemaker wearers and others with medical implants. Stay clear. Keep tools and medical implements away.
- To avoid damage keep magnetic media such as computer disks, credit cards, and tapes away. 
- Warning. Xe lamp source. Avoid direct exposure to the beam or to scattered light. Block beam before making modifications to the optical path. 

## Magnetic Circular Dichroism

### Set-up:
1. Turn on recirculating chiller.
2. Turn on Electro-Magnet. Set to Voltage controlled Amp output. Suggest to set to 20V = 0.966T Check the field by lowering Gaussmeter probe into beam path. 
3. Turn on PEM. Should be set to remote control. 1f (first harmonic) = 50.050kHz
4. Turn on Chopper, 830 Hz. 
5. Turn on both lock-in amplifiers.
6. Turn on monochromator. It will cycle through wavelengths and end on white light.
7. Turn on Gaussmeter and measure at center of magnet bore. [NOTE: If Magnet is warming or cooling, the amperage will change and the field will drift. Allow field to stabilize before collecting data.]
8. Turn on (if off) Photodiode at the power supply and at Gain amplifier if applicable. Green light means on. 
9. Test software connectivity of PEM, monochromator and lock-in amplifiers.

### Testing Connectivity of Components.
NOTE: If the MCD_automatedcollector is running, testing connectivity may interrupt the software's control over the component. Do not run this at the same time. 
1. Run CM-CDemo as administrator. This is a sample program written to communicate with the monochromator. Set port to COM4. You may test setting to a visible wavelength like 530nm. Use EXIT to exit program. Do not X the window. 
2. Run PEM control software. Click update frequency. It should display 50050 Hz. 
3. Run Zurich Instruments LabOne. Plotter can help verify connectivity. You should see data streaming even if it is very small signal (~nV).

### Checking Absorptivity 

If your absorptivity is ~0.80-0.95, you may move to the next step. 

1. Clean cuvette to make a blank:
    - Empty current content into waste.
    - Blot on Kim Wipes and air dry with pipette against air compressor.
    - Rinse cuvette with toluene 2-3 times.
    - Fill cuvette with toluene.

2. To blank:
    - Flip the mirror on the lamp to allow light into spectrometer.
    - Insert blank into spectrometer.
    - Create a new Absorbance experiment on the spectrometer interface.
    - Select Auto Range Finder.
    - Set Boxcar to 2.
    - Collect reference spectrum (click on the light bulb) as is with blank.
    - Collect dark spectrum (click on the dark bulb) when light source is covered.
    - Background with lamp on should be minimal. 

3. Prepare sample:
    - Empty the blank’s content into waste.
    - Rinse cuvette with toluene. 
    - Blot on Kim Wipes and air dry with pipette against air compressor.
    - **DO NOT** rinse cuvette with sample unless there is plenty of sample.
    - Fill cuvette with sample.
    - Check that the sample has an absorbance of < 1.

### MCD Experiment Setup:

1. Center the sample in the beampath in the sample holder in the magnet.

2. Using LabView Software:
   - Set PEM to COM1. 
   - Monochromator should already be set to COM4. 
   - On the MCD interface click on “Run” and choose the destination folder. Fill in the following parameters:
   - Select a save-to folder for files.
   - Save as: SampleName_initials_Tvalue_Wavelength-Range_pos/neg
        - Example: ZnTPP_SPS_966mT_400-500_pos
   - Give a unique name. Non-unique names will overwrite files. 
   - Set parameters. 
       - B-field: what you record during Equipment Check.
       - Path Length: 0.002 (2 mm is 0.002m) 
       - Points: 300
       - Sr830 Sensitivity: 0.5 V
       - Start & End: Wavelength range. The lower bound is 400nm. The upper bound is 1000 nm. You should collect from 400- your shortpass filter cut-off. Then collect from longpass filter cut-on to 1000nm. 
       - Step Size: 2
   - Click OK to run the collection. 
   - Troubleshooting: If a run fails and the wavelength is set to 666 there is a software error.

**Note on Bandpass Filters** 
You must collect 4 spectra. A forward and reverse field direction for both shortpass and longpass badwidths. Here is an example. 
Start the collection with +20.00V on the Power Supply and with a range of 400-500nm. Afterward, start a second collection with -20.00V on the Power Supply with the same range. Then the third collection will have a -20.00V but a range of 500-700nm, and the fourth will have the same range but a +20.00V.
This yields:
- Run 1: 400-500 Positive
- Run 2: 400-500 Negative
- Run 3: 500-700 Negative
- Run 4: 500-700 Positive


Notes on present port settings:
Although you will not likely need this information, it is documented for possible debugging. 
PEM : COM1
Monochromator : COM4 
Zurich Lock-in Amp. : COM 2 