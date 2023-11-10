# Further steps to do

After you have successfully flashed your printer and have your Pi running, you have further steps to do.
These are the specific Klipper config for your printer.
These tasks are mainly:

- Calibrate PID Settings for both extruders and the heat bed.
- Configure E-Steps of your Steppers
- Calibrate your Probe
- Calibrate your Resonance Compensation values
- Calibrate Pressure Advance
- Calibrate the offsets of your extruders
- ...

The most parts of the above are documented at the [Klipper Homepage](https://www.klipper3d.org/)

## Check correct settings for the Z-Tilt function.

If you experience issues by initiating the Z-Tilt Function, than you have the wrong machine settings in your _printer.cfg_. In this case you have to change the Settings from the STM`32 to GD32 or vice versa. This is because the printer is shipped with different chips, which need different configurations.

## Don't forget to edit the Startcodes of your Slicer!

Furthermore **you have to edit the Start Codes for your Slicer**. Please have a look at **Cura Profile** or **Prusasclicer Profile**
Please note, that at the moment only Cura <= 5.2 is supported. At higher versions we have encountered issues with Copy, Mirror and Dual Mode.