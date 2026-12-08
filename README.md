# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date : 15.10.26

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PEOCEDURE:
STEP1.
- Open Autodesk Fusion 360 and create a New Part Design.
- Set the document units to millimetres (mm).
- Select Create Sketch and choose the XY plane for drawing the base plate.

STEP 2.
- Select Create > Slot > Center-to-Center Slot.
- Draw an elongated slot-shaped profile for the base plate.
- Set the width to 36 mm using R18 at both rounded ends.
- Set the distance between the two end centres as 56 mm.
<img width="457" height="401" alt="image" src="https://github.com/user-attachments/assets/efd30c38-cc4b-4c6e-be35-aa208f3822a3" />

STEP 3.
- Select Create > Circle > Center Diameter Circle.
- Draw two circles of diameter 16 mm at the centres of the rounded ends.
- Click Finish Sketch to complete the base plate drawing.
<img width="552" height="400" alt="image" src="https://github.com/user-attachments/assets/38af1dd6-428d-41e0-a4c3-22d3de6557db" />

STEP 4.
- Select Create > Extrude and choose the slot-shaped profile.
- Make sure that the two circular profiles are not selected.
- Extrude the base plate upward by 8 mm and click OK.
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/74d503a7-c290-476e-96ef-173f7f8d2396" />

STEP 5.
- Select the top face of the base plate and create a new sketch.
- Choose Two-Point Rectangle and draw a rectangle of 40 mm length and 10 mm breadth.
- Keep the rectangle between the two circles with its top side along the top side of the slot.
- Use Sketch Dimension and set the horizontal distance as 8 mm.

STEP6.
- Click Finish Sketch and select the rectangular profile.
- Choose Create > Extrude.
- Extrude the rectangle upward by 32 mm.
- Set the operation to Join and click OK to form the vertical support.
<img width="460" height="400" alt="image" src="https://github.com/user-attachments/assets/a4cd9d1e-0893-4ab3-ad33-c7769d5b7220" />

STEP 7.
- Select the top face of the horizontal arm and create a new sketch.
- Choose Line and draw a line of 32 mm from the centre of the outer side of the rectangle.
- Select Center Diameter Circle and draw two concentric circles of diameter 30 mm and 20 mm at the endpoint.
<img width="405" height="292" alt="image" src="https://github.com/user-attachments/assets/fa125294-5326-456a-827a-70306cba567a" />

STEP 8.
- Draw two lines from the endpoints of the rectangular profile so that they touch the circle.
- Select Constraints > Tangent and apply it between the lines and circle on both sides.
- Use Trim to remove the extra line portions and the lower part of the 30 mm circle.

STEP 9.
- Click Finish Sketch and select the newly created profile.
- Choose Create > Extrude and exclude the inner circle.
- Extrude the profile downward by 10 mm.
- Keep the operation as Join and click OK.
<img width="512" height="378" alt="image" src="https://github.com/user-attachments/assets/dca228e8-9a8e-4a94-a438-1ef7232382f6" />

STEP 10.
- Select the newly extruded profile and create a new sketch.
- At the centre of the circular hole, draw two concentric circles of diameter 20 mm and 30 mm.
- Click Finish Sketch and select the circular profile, excluding the inner circle.
- Extrude it upward by 10 mm and set the operation to Join.
<img width="562" height="401" alt="image" src="https://github.com/user-attachments/assets/c726baac-0cca-4a2c-864e-2064022e0aa1" />

STEP 11.
- Select the base plate and create a sketch using Center Rectangle.
- Draw a rectangle of 12 mm length and 52 mm breadth at the centre of the lower side of the slot.
- Use Modify > Trim to remove the rectangular portions outside the slot profile.
- Finish the sketch and extrude the remaining profile to a height of 32 mm.

STEP 12.
- Select Modify> Chamber and the top edge by 26 mm and bottom edge by 32mm.
- Save the completed design and select Design > Drawing > From Design.
- Choose the required drawing standard, sheet size and orientation, then place the base, front, side, top and isometric views.
- Use the Dimension tool to add the required dimensions and annotations.
<img width="512" height="446" alt="image" src="https://github.com/user-attachments/assets/26f535d7-f36e-4e72-ac1a-9f4bb182891c" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

## Output:
<img width="900" height="600" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/9b1c96d7-9fc5-4dff-bbad-acf84031fa9d" />
<img width="900" height="600" alt="Screenshot (44)" src="https://github.com/user-attachments/assets/6bfac745-d70e-4736-8fc2-f58e7000c2a7" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


