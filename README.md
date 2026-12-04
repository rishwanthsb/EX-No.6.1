# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 30/11/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move:
Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

1. Launch Autodesk Fusion 360 and start a new design. Configure the 
units to millimetres, and then save the file using the required name.

2. Component 1 — Base plate: Select the Top Plane and click Create 
Sketch. Using the Line tool, sketch the outline of the plate with edges 
measuring 20, 30, 25, and 20 mm; slanted edges of 26.47, 26.47, and 
20.62 mm; and a stepped cut-out measuring 14.2 and 27.8 mm. 
Verify that the overall size is 65.29 × 63.41 mm. Apply the 
dimensions using the Sketch Dimension tool, then use the Fillet tool 
to add the R3 corner.

<img width="507" height="377" alt="image" src="https://github.com/user-attachments/assets/1b5fdf0b-3f26-4b59-8823-b7e0ea5f0857" />

3. In the same sketch, use the Center Diameter Circle tool to create the 
two Ø6 holes in the upper-left positions and the Ø4 holes at the other 
marked positions. Use Slot (Center to Center) to create the 15 mm 
slot. Position the holes and slot as shown in the drawing, then click 
Finish Sketch.

<img width="576" height="492" alt="image" src="https://github.com/user-attachments/assets/e94746c9-93d6-422a-b581-719a5c6c032f" />

4. Click Extrude and select the profile, leaving the holes and slot 
unselected. Enter 4 mm, choose New Component under Operation, 
then click OK.

<img width="397" height="582" alt="image" src="https://github.com/user-attachments/assets/b64fa0d8-1e9e-4a6a-bc38-5629083f4e98" />

5. Component 2 — Gear linkage: Select the Top Plane and click Create 
Sketch. Draw the gear as an R15 circle with an R3 hole at its centre. 
Use the Line tool and Tangent constraints to draw the arm below it, 
ending in a bottom circle of R5 with an R3 hole. The overall size 
should be 71.97 mm long and 31.97 mm wide.

6. Draw the gear teeth around the circumference as shown in detail A 
(4:1). Sketch one tooth using dimensions of 1, 0.71, 1.54, 2.06, and 
0.47 mm. Use Circular Pattern to repeat it around the centre point, 
then use Trim to remove unwanted portions. Click Finish Sketch.

<img width="425" height="536" alt="image" src="https://github.com/user-attachments/assets/ed8148a4-2e06-49a4-8678-e943df52037e" />

7. Click Extrude, enter 4 mm, choose New Component, then click OK. 
Create the second gear linkage using Ctrl+C and Ctrl+V, or Mirror, so 
the assembly has two gears that mesh with each other.

8. Component 3: Select the Top Plane and click Create Sketch. Draw 
two end circles with their centres 45 mm apart. Join them with two 
tangent lines, using the Line tool and Tangent constraint to form a 
neck 36.34 mm long. Add a Ø6 hole at the centre of each end circle. 
The overall length should be 55 mm. Click Finish Sketch.


9. Click Extrude, enter 4 mm, choose New Component, then click OK. 
Create the second link by copying the component with Ctrl+C and 
Ctrl+V.


10. Component 4: Select the Top Plane and click Create Sketch. Use the 
Line tool to draw the finger profile with long edges of 113 and 74 
mm; notch dimensions of 12, 30, and 4.59 mm; angles of 44.96° and 
154.44°; and tip dimensions of 7 and 9.9 mm. Draw the bottom end 
with an R6 curve and two R3 holes 25 mm apart. The overall size 
should be 149.84 × 58.99 mm. Use Fillet to add the R3 corners, then 
click Finish Sketch.

11. Click Extrude, enter 10 mm, choose New Component, then click OK. 
Create the second finger by copying the first or using a Mirror to 
make the opposite hand.

<img width="550" height="475" alt="image" src="https://github.com/user-attachments/assets/4bf84805-d565-4f71-affb-096ed45fecb7" />

12. Assembly: Open the Assemble menu and click Joint. Select the hole 
centres or faces to connect. Set the joint type to Revolute for the 
gear linkages on the base plate, the links on the gear arms, the 
fingers, and the fingers on the base plate. Use Rigid only for parts 
that should not move. Finally, use Motion Link or drag the arm to 
check that the two gears mesh properly.

13. Check that all parts move properly and do not overlap or interfere 
with one another.

14. When everything looks correct, switch to the Drawing workspace and 
create an ISO standard drawing. Add the front, side, and isometric 
views, along with the dimensions and a parts list showing Item, Qty, 
Part Number, and Material: Steel. Check the views, then save the 
drawing.

<img width="365" height="493" alt="image" src="https://github.com/user-attachments/assets/e85c4a68-acae-4091-ad5f-4bda78dfa9f0" />







## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:

<img width="742" height="375" alt="image" src="https://github.com/user-attachments/assets/e80af023-0528-4b45-9921-f783dfb918ac" />

<img width="752" height="546" alt="image" src="https://github.com/user-attachments/assets/0fa70986-e12f-4ce7-ae52-3f1d18041eea" />



## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
