# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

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

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

Step 1: Create New Design

1.Open Fusion 360 and start a new design.

2.Go to the design settings and change the design type from Parametric to Hybrid.

<img width="356" height="200" alt="Screenshot 2026-12-10 111304" src="https://github.com/user-attachments/assets/ce54a403-0999-4c43-a982-19a1fb89d6ce" />

Step 2: Base Plate

1.Choose the Top plane and start a new sketch.

<img width="212" height="163" alt="Screenshot 2026-11-24 143856" src="https://github.com/user-attachments/assets/4760d534-4ccd-4366-9b4c-494ef2f39c00" />

2.Draw the outline of the base plate using the Line tool.

<img width="280" height="207" alt="Screenshot 2026-11-24 142531" src="https://github.com/user-attachments/assets/dbbdd0c7-c5f8-4372-8537-00596aadf161" />

3.Enter the given dimensions as shown in the drawing.

4.Draw the mounting holes using the Circle tool with 6 mm diameter.

<img width="546" height="310" alt="Screenshot 2026-11-24 142605" src="https://github.com/user-attachments/assets/085fcfc7-4ab7-454b-90ca-1d9f1f7e547c" />

5.Draw the centre slot using the Slot tool.

<img width="217" height="315" alt="Screenshot 2026-12-08 214353" src="https://github.com/user-attachments/assets/19ec9e34-3640-49f7-89d7-b3bba3d51e37" />

6.Add the required dimensions and click Finish Sketch.

<img width="155" height="92" alt="Screenshot 2026-11-24 142805" src="https://github.com/user-attachments/assets/8f3e99a0-ab29-4199-a19f-e846543a65f7" />

7.Extrude the sketch to a thickness of 4 mm.

<img width="211" height="255" alt="Screenshot 2026-11-24 143634" src="https://github.com/user-attachments/assets/7bdcc60a-6290-4cba-b159-0ecd9ba7f1c1" />

Step 3: Gear Linkage

1.Start a new sketch on the Top plane.

2.Draw a circle of radius 15 mm at the centre.

3.Draw the outer gear teeth using the required dimensions.

4.Draw the connecting arm using the Line tool.

<img width="280" height="207" alt="Screenshot 2026-11-24 142531" src="https://github.com/user-attachments/assets/77cb3045-eb35-4f56-a1df-37e164d411d9" />

5.Draw the required holes using the Circle tool.

6.Apply the given dimensions and click Finish Sketch.

<img width="155" height="92" alt="Screenshot 2026-11-24 142805" src="https://github.com/user-attachments/assets/0e16b8ab-d4e8-4e01-be4a-d24da25f8dd1" />

7.Extrude the sketch to a thickness of 4 mm.

<img width="211" height="255" alt="Screenshot 2026-11-24 143634" src="https://github.com/user-attachments/assets/d2fd1908-bf83-4d67-9ba9-11fea98cce9e" />

Step 4: Finger

1.Start a new sketch on the Top plane.

<img width="212" height="163" alt="Screenshot 2026-11-24 143856" src="https://github.com/user-attachments/assets/54acec3d-67f9-4b38-91d8-3f6139908f44" />

2.Draw the gripping finger outline using the Line and Arc tools.

<img width="280" height="207" alt="Screenshot 2026-11-24 142531" src="https://github.com/user-attachments/assets/0c26e45f-194e-4229-9031-7eca41804a44" />

3.Draw the rounded ends using the given radius dimensions.

4.Apply the given length and angle dimensions.

5.Click Finish Sketch and extrude the sketch to a thickness of 10 mm.

<img width="211" height="255" alt="Screenshot 2026-11-24 143634" src="https://github.com/user-attachments/assets/c88671f6-f585-42f5-999c-3e1ec8fbbc2d" />

Step 5: Connecting Link

1.Start a new sketch on the Top plane.

2.Draw a straight link using the Line tool.

<img width="280" height="207" alt="Screenshot 2026-11-24 142531" src="https://github.com/user-attachments/assets/7ccd1d06-669a-4300-9131-5157f713b667" />

3.Draw circles of 6 mm diameter at both ends.

4.Maintain the centre-to-centre distance of 45 mm.

5.Join the circles using lines to form the link.

6.Click Finish Sketch and extrude the sketch to a thickness of 4 mm.

<img width="211" height="255" alt="Screenshot 2026-11-24 143634" src="https://github.com/user-attachments/assets/bcfde696-b8e1-4eb0-9150-6402b1f176e6" />

Step 6: Assembly

1.Check all the bodies in the Browser panel.

2.Use Create Components from Bodies to convert each body into a separate component.

3.Select the base plate as the main component.

4.Position the gear linkage, finger and connecting link in their respective places.

5.Use the Joint command to connect all the components.

<img width="256" height="390" alt="Screenshot 2026-12-06 160726" src="https://github.com/user-attachments/assets/122c857e-33cc-497c-8157-a03629468f16" />

6.Use the required Revolute and Rigid joints to complete the assembly.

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

<img width="1008" height="721" alt="Screenshot 2026-12-10 110311" src="https://github.com/user-attachments/assets/486ddb59-b8da-444c-b48b-931f595c7003" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
