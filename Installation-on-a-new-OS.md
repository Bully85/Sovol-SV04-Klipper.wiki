# Installation on a new OS 

Using the Raspi Imager, install Mainsail OS from 'Other specific-purpose OS' -> '3D printing' -> 'Mainsail OS'.
Then boot your Raspi, connect via SSH, and install [Kiauh](https://github.com/th33xitus/kiauh). 

Now follow the [Instructions](https://github.com/Bully85/Sovol-SV04-Klipper/wiki/Installation-on-an-Existing-OS) to overwrite the default Klipper install with this one.

Once done connect via SFTP/SCP, and transfer all the files from this repo's 'config' folder into 'printer_data/config/'.
Reboot the Raspi for good measure, and you're done.