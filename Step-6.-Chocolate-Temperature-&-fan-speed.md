## 1. Getting started with MANU Easy 3D Food Printer

1. Unboxing and getting the printer ready
2. Connect wifi
3. Setup Simplify3D
4. Cleaning, preparation & filing
5. First print
6. `Temperature & Fan speed`
7. Slicing best practices
Slide

## 2. Simplify3D

To access FFF Settings in Simplify3D:

1. On the Simplify3D software page, click on "Add" [1] to initiate the process.
2. This action will bring up the FFF Settings.

## 3. Simplify3D - Printing Temperature

To adjust the printing temperature:

1. Click on "Show Advanced" [1] to expand FFF Settings.
2. Navigate to the Temperature tab [2].
3. Double-click on the section marked by [3] in the picture.
4. Adjust the temperature value as desired (in Celsius).
5. After changing values, click "Update Profile" [4] to save the modifications.

## 4. Simplify3D - Right Fan Speed (F0)

To adjust the right fan speed:

1. Click on "Show Advanced" [1] to expand FFF Settings.
2. Navigate to the Cooling tab [2].
3. Double-click on the section marked by [3] in the picture.
4. Edit the fan speed to the desired value.
5. After changing values, click "Update Profile" [4] to save the modifications.

## 5. Duet - Cylinder Temperature at Rest

To adjust the cylinder temperature:

1. Under "File Management," click on "System" [1].
2. A new section will pop up. On the fourth row, click on "config.g" [2].
3. The "Config.g" page will appear.

## 6. Duet - Cylinder Temperature at Rest - config.g

1. On the config.g page, scroll down to the end of the pages [1.].
2. Under the Miscellaneous section, look for the code line "M104 S38" [2.].
   - 38°C is the temperature of the cylinder in the rest position.
3. To change it to the desired temperature:
   Place your desired temperature after "M104 S".
   Note: Temperatures are in Celsius (°C).
   For example [3], if you want to change it to 34, the line becomes "M104 S34".
4. Click "Save" [4] to apply and save the changes.

## 7. Duet - Left Fan Speed (F1) - config.g

1. On the config.g page, scroll down through the pages [1.].
2. Look for the code line "M106 P1 S26 H-1" under the Fans section [2.].
   - The number 26 represents the speed of the fan.
   - Fan speed can range from 0 to 250.
3. To change the value:
   Replace 26 with your desired value.
4. Click "Save" [4] to apply and save the changes.

## 8. Changing Fan Speed While Printing

1. Click on "Status" [1].
2. Navigate to the Fans section [2].
   - Locate "Fan 0" and "Fan 1".
3. Adjust the slider to change the speed of the fan.
   - It's recommended to use the default low fan speed.

## 9. 

