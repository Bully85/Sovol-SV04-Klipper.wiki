# Further steps to do

After you have successfully flashed your printer and have your Klipper Instance running, you have further steps to do.
You have to customize the specific Klipper config / settings for your printer.
These tasks are mainly:

- Calibrate PID Settings for both extruders and the heat bed.
- Configure E-Steps of your Steppers
- Calibrate your Probe
- Calibrate your Resonance Compensation values
- Calibrate Pressure Advance and Flow
- Calibrate the offsets of your extruders
- ...

The most parts of the above are documented at the [Klipper Homepage](https://www.klipper3d.org/)

Most of the configuration can be done in the _printer.cfg_ file. There are further comments in it.

## Check correct settings for the Z-Tilt function.

If you experience issues by initiating the Z-Tilt Function, than you have the wrong machine settings in your _printer.cfg_. In this case you have to change the Settings from the STM`32 to GD32 or vice versa. This is because the printer is shipped with different chips, which need different configurations.

## Don't forget to edit the Startcodes of your Slicer!

Furthermore **you have to edit the Start Codes for your Slicer**. Please have a look at **Cura Profile** or **Prusasclicer Profile**
Please note, that at the moment only Cura <= 5.2 is supported. At higher versions we have encountered issues with Copy, Mirror and Dual Mode.