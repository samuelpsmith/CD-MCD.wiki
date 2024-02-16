#Standard Operating Procedures

### Magnetic Circular Dichroism
Set-up:

1. Turn on Electro-Magnet. Set to Voltage controlled Amp output. Set to 20 Volts. Magnet will eventually warm, stabilizing at 2.67 Amps.
2. Turn on PEM. Should be set to remote control. 
3. Turn on Chopper, 830 Hz. 
4. Turn on both lock-in amplifiers.
5. Turn on Monochrometer. It will cycle through wavelengths and end on white light.
6. Turn on Gaussmeter and measure at center of magnet bore. [NOTE: If Magnet is warming or cooling, the amperage will change and the field will drift. Allow field to stabilize before collecting data.]
7. Test software connectivity of PEM, monochrometer and lock-in amplifiers.

Using LabView Software:
1. Click Run.
2. Select folder for files.
3. Give a unique name. Non-unique names will overwrite files. 
4. Set parameters. 0.5V is the lock-in amplifier sensitivity. 
5. Click OK to run.
6. Troubleshooting: If a run fails and the wavelength is set to 666 there is a software error.

Running MCD:
1. Run a positive field blank by setting magnet to 20V
2. Run a negative field blank by setting magnet to -20V
3. Run a positive field sample
4. Run a negative field sample