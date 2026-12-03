# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 11.11.26
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step 1:Create Central Arch  
Setup Units: Open Autodesk Fusion 360, create a new design file, and verify under Document 
Settings that units are set to Millimeters (mm).  
Select Sketch Plane: Click Create Sketch and select the Front Plane (XY plane).  
Draw Arch Profile: Sketch the central arch profile with an outer radius of RIIOmm along with 
the bottom intern3al rectangular undercut slot measuring 120mm wide and 60mm high 
<img width="742" height="528" alt="image" src="https://github.com/user-attachments/assets/51aefd4d-9f3d-49a6-bc57-90049f18f0cc" />
• Extrude Profile: 
Finish the sketch, select Extrude (E), pick the profile, set it to extrude symmetrically to a total 
width of 150mm, and set Operation = New body  
<img width="457" height="573" alt="image" src="https://github.com/user-attachments/assets/9b117e43-70ad-4cca-8e1f-81b2cf3f749b" />
<img width="766" height="597" alt="image" src="https://github.com/user-attachments/assets/0323215d-c683-4b51-90c7-627c11e8f57f" />
Step 2:Create Base-Flange Using Offset Plane 
• Create Offset Plane: Go to Construct > Offset Plane, select the Top Plane (XZ plane) or the 
bottom reference plane of the arch, and input the required offset distance to position it at the 
bottom base level. Click OK 
<img width="457" height="388" alt="image" src="https://github.com/user-attachments/assets/9dc997f2-f172-4e09-9d15-44c90adf4eb4" />
• Sketch on Offset Plane: Select the newly created offset construction plane and dick Create 
Sketch 
• Draw Base Profile: Draw the outer footprint of the base plate: an overall length of 420mm 
with rounded ends of radius R60mm and a total width of 150mm  
• Extrude Base: Finish the sketch, select Extrude (E), pick the base profile, extrude it upward to 
a thickness of 30mm, and set Operation = Join.  
<img width="442" height="567" alt="image" src="https://github.com/user-attachments/assets/a2c962fb-037c-46d0-8935-56a3dc27aec9" />
Step 3:Create End Holes in the Base Flange 
• Select Sketch Plane: Select the top flat surface of the left or right base flange extension and 
click Create Sketch 
. • Draw Circles: Draw circles of diameter $\emptyset 40\text{ mm}$ concentrically aligned with 
the R60 rounded arc centers on both ends of the flange. 
<img width="773" height="356" alt="image" src="https://github.com/user-attachments/assets/ce2ba4f7-2c2b-4ac9-bfca-7ba445784de2" />
• Cut Extrusion: 
Finish the sketch, launch Extrude (E), select both circle profiles, set Operation = Cut, and set 
Extent = All to bore clean through the 30mm base flange. 
<img width="415" height="623" alt="image" src="https://github.com/user-attachments/assets/9ba7da85-c2e6-4980-a584-7e3d275f922f" />
<img width="727" height="521" alt="image" src="https://github.com/user-attachments/assets/5c057cc7-2464-4899-9f91-c66875f4770a" />
Step 4:Create Central Hole 
• Select Sketch Plane: Select the top curved apex face of the central arch dome as your 
sketch plane and click Create Sketch  
• Draw Circle: Draw a circle with a diameter of 20 mm centered precisely at the midpoint of the 
arch.  
<img width="772" height="385" alt="image" src="https://github.com/user-attachments/assets/08cb9781-b57f-40dd-a0e8-eb2e499b738d" />
• Cut Extrusion: Finish the sketch, select Extrude (E), pick the circle profile, set Operation = 
Cut, and set Extent = All (or through the arch wall down into the internal cavity). 
<img width="451" height="613" alt="image" src="https://github.com/user-attachments/assets/2f97f03d-d1e2-44f3-9703-4537918e072f" />
<img width="736" height="567" alt="image" src="https://github.com/user-attachments/assets/804929d9-4138-468f-a0f7-3a09cb88e26e" />

## OUTPUT:

<img width="762" height="541" alt="image" src="https://github.com/user-attachments/assets/ef1c7f93-0249-4401-be7f-1081eb0ed55d" />

## RESULT:
Thus, 3D model is created from orthographic projection.



