## 1. Getting started with MANU Easy 3D Food Printer

1. Unboxing and getting the printer ready
2. Connect wifi
3. Setup Simplify3D
4. Cleaning, preparation & filing
5. First print
6. Temperature & Fan speed
7. `Slicing best practices`

## 2. Nozzle Size Adjustments

1. Under the "Show Advanced" tab, access the Extruder section.
2. Modify settings for:
   - Nozzle diameter
   - Extrusion width
3. Proceed to the Layer section.
   - Adjust the value for primary layer height.
4. Ensure values align with the specifications provided in another tab.

## 3. Nozzle Size Adjustments

Nozzle diameter: 1 mm
Extrusion width: 1 mm
Primary layer height: 0.4 mm

## 4. Modifying Object Size

- Free downloaded STL files may not always match the chocolate profile, as most models are designed for smaller nozzle sizes.
- As chocolate nozzle sizes vary from 0.8 to 1.6, models with smaller thicknesses than the nozzle size may not be sliceable.
- Scaling the object allows you to adjust its size accordingly.

## 5. Hollow Prints

For chocolate prints, hollow objects are often more successful:

1. Infill Percentage - Zero
   - Adjust infill percentage to zero.

2. Top and Bottom Solid Layers
   - Navigate to the Layer section under Show Advances tab.
   - Set the number of top and bottom layers:
     a. Prefer 0 to 2 bottom layers; more than 2 may cause issues.
     b. Avoid top layers and set it to zero; lack of infill to support top layers might cause issues.

3. Merge All Outlines into a Single Solid Model
   - Sometimes useful for certain models; experiment with enabling and disabling:
     a. Enable or disable this setting based on how it affects the model.

## 6. Print Multiple Parts:

- Select the model, press Ctrl+D
  - A small menu will appear, specify the desired number of additional models and click "Copy."
- Printing multiple models can decrease average print time per part and improve success rates due to better cooling. 

## 7. Solid Part/Filled Part:

1. Infill
   a. Infill percentage can range from 20% to 40% depending on the model.
2. Print Multiple Part Bodies
3. Top and Bottom Solid Layers
   a. Use 1 to 2 bottom layers to avoid mess.
   b. For top layers, use 2 or 3 layers.
4. Speed
   a. Decrease printing speed for filled parts as they take longer to print.
5. Fan Speed
   a. Highly recommended not to change fan speed if possible.
   b. If needed, a 10-20% increase can be considered.
6. Merge All Outlines into a Single Solid Model
   a. Useful in some models, but may cause issues in others. Try enabling/disabling to see what works best.

## 8. Troubleshooting:

1. Dot-Dot Line on 1st Layer
   a. Nozzle is too high from the bed. Lower the nozzle height.
   b. Adjust nozzle height accordingly.

2. Wave-like Shape Formation
   a. Excessive heat causes slow cooling of chocolate, leading to sagging. Lower the temperature to 32-34 degrees Celsius by adding broken chocolate pieces.
   b. Check printer standby temperature.

3. Gap Between Lines
   a. Nozzle might be dirty. Clean the nozzle.


