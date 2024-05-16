

### Magnetic Circular Dichroism
Set-up:
1. Turn on recirculating chiller.
2. Turn on Electro-Magnet. Set to Voltage controlled Amp output. Suggest to set to 22.4V 3.36Amp = 0.7T
3. Turn on PEM. Should be set to remote control. 1f (first harmonic) = 50.050kHz
4. Turn on Chopper, 830 Hz. 
5. Turn on both lock-in amplifiers.
6. Turn on monochromator. It will cycle through wavelengths and end on white light.
7. Turn on Gaussmeter and measure at center of magnet bore. [NOTE: If Magnet is warming or cooling, the amperage will change and the field will drift. Allow field to stabilize before collecting data.]
8. Turn on (if off) Photodiode at the power supply and at Gain amplifier if applicable. Green light means on. 
9. Test software connectivity of PEM, monochromator and lock-in amplifiers.

Testing Connectivity of Components.
1. Run CM-CDemo as administrator. This is a sample program written to communicate with the monochromator. Set port to COM4. You may test setting to a visible wavelength like 530nm. Use EXIT to exit program. Do not X the window. 
2. Run PEM control software. Click update frequency. It should display 50050 Hz. 
3. Run Zurich Instruments LabOne. Plotter can help verify connectivity. You should see data streaming even if it is very small signal (~nV). 

Using LabView Software:
1. Set PEM to COM1. 
2. Monochromator should already be set to COM4. 
3. Click Run.
4. Select folder for files.
5. Give a unique name. Non-unique names will overwrite files. 
6. Set parameters. 0.5V is the lock-in amplifier sensitivity. 
7. Click OK to run.
8. Troubleshooting: If a run fails and the wavelength is set to 666 there is a software error.

Running MCD:
1. Run a positive field blank by setting magnet to 20V
2. Run a negative field blank by setting magnet to -20V
3. Run a positive field sample
4. Run a negative field sample


Notes on present port settings:
Although you will not likely need this information, it is documented for possible debugging. 
PEM : COM1
Monochromator : COM4 
Zurich Lock-in Amp. : COM 2 