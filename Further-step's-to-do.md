# Further steps to do

After you have successfully flashed your printer and have your Pi running, you have further steps to do.
These are the specific Klipper config for your printer.
These tasks are mainly:

- Calibrate PID Settings for both extruders and the heat bed.
- Configure E-Steps for your Extruders
- Calibrate your Probe
- Calibrate your Resonance Compensation values
- Calibrate Pressure Advance
- Calibrate the offsets of your extruders
- ...

The most parts of the above are documented at the [Klipper Homepage](https://www.klipper3d.org/)

## Don't forget to edit the Startcodes of your Slicer!

Furthermore **you have to edit the Start Codes for your Slicer**. Please have a look at **Cura Profile** or **Prusasclicer Profile**
Please note, that at the moment only Cura <= 5.2 is supported. At higher versions we have encountered issues with Copy, Mirror and Dual Mode.