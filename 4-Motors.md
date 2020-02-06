# Linear Servos
The project is currently making use of three different types of linear servo motors. These are the following types from Tecnotion:
- UF6
- UM3
- UC3

All three motors require a motor definition file in the LASAL software. This file is provided by SigmaControl for the project. The files have to be added to the project in the files explorer of LASAL as shown in the figure below. For each motor there has to be a separate file.
<p align="center">
  <img src="./figures/motor_files_explorer.jpg" halign="center">
</p>

Clicking on the motor file opens the properties window. The axis that the motor belongs to has to be specified here under the "ObjectName". Make sure you don't have to files linked to the same axis.
<p align="center">
  <img src="./figures/motor_files_properties.jpg" halign="center">
</p>

## Dias Drive
The linear servos can best be tested with the so called DiasDrive manager. To use it the motor file needs to be loaded as described above. Then an online connection has to be established. Now the DiasDrive symbol above the file browser can be selected.
<p align="center">
  <img src="./figures/diasdrive_selection.jpg" halign="center">
</p>
Now the drive should be set online. There should be an option in the toolbar for the DiasDrive. Switch it to online and a selection for an axis should appear.
<p align="center">
  <img src="./figures/diasdrive_online.jpg" halign="center">
</p>
<p align="center">
  <img src="./figures/diasdrive_select.jpg" halign="center">
</p>
After the selection is complete a new window with the DiasDrive config should open. You may have to enable it in the view tab of the toolbar (it is called Drive Pane).
<p align="center">
  <img src="./figures/diasdrive_config.jpg" halign="center">
</p>
In this window the "Speed Controller Service Mode" can be activated which should move the motor if everything is connected correctly and the motor file was loaded as described above. When pressing the enable button the motor might do a few seconds to find its correct commutation using the wake and shake technique.

# Stepper Motor
The stepper motor is open-loop controlled using the steps as a position counter. It does not require a motor file like the linear servos and should just work "out of the box" with the stepper cards.
Not synced right now.

# DC Motor


