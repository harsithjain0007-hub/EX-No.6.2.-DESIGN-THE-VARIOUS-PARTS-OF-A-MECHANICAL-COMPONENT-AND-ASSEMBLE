# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:03/12/2026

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
## Step 1: Set up the design
Open Fusion 360 and start a new design in mm. Save it as "Chair Parts". Make each part
as its own component using Assemble > New Component.

## Step 2: Make the seat
In the Seat component, start a sketch on the front plane. Draw a rectangle from the origin,
set it to 35 mm wide and 6 mm high, and finish the sketch. Press E and extrude it 50 mm as
a New Body.
<img width="740" height="430" alt="Screenshot 2026-12-03 081130" src="https://github.com/user-attachments/assets/104956b4-93c8-4470-bf87-f9bc1cc80eaf" />

## Step 3: Make the legs
In the Leg component, start a sketch on the bottom face of the seat. Draw a 6 x 6 mm
square at each corner and finish the sketch. Extrude the four squares 40 mm downward as
a New Body.
<img width="508" height="553" alt="Screenshot 2026-12-03 081148" src="https://github.com/user-attachments/assets/d95b08ad-2fa0-4c12-971c-ba1fd4cc605e" />

## Step 4: Make the back posts
In the Back Post component, start a sketch on the side plane. Draw a slanted post that is 6
mm wide and 56 mm high, leaning backward from the rear edge of the seat, and finish the
sketch. Extrude it 6 mm as a New Body, then repeat on the other side to get two posts.
<img width="812" height="820" alt="Screenshot 2026-12-03 081214" src="https://github.com/user-attachments/assets/af1e1b66-42f0-4608-b3ae-9c689389a8cb" />

## Step 5: Add the rounded top and cross rails
Start a new sketch on the side plane and round the top of the post. Mark two rails, each 4
mm thick: the first 12 mm below the top and the second 16 mm below the first. Extrude the
rails between the two posts as a New Body in a Rail component.
<img width="805" height="745" alt="Screenshot 2026-12-03 081231" src="https://github.com/user-attachments/assets/28e9f1fe-7d85-4415-a185-ed4b022d2e13" />

## Step 6: Assemble the parts
Create a new design and save it as "Chair Assembly". Go to Insert > Derive, select "Chair
Parts", tick all the components and click OK. Press M (Move) to place the legs under the
seat corners, the posts at the rear edge and the rails between the posts. Then use Modify >
Align to fit the faces of each part exactly.

## Step 7: Check the model and make the drawing
Rotate the model and check the sizes: seat 35 x 50 x 6 mm, legs 6 x 6 x 40 mm and an
overall height of 102 mm. Save the assembly and go to File > New Drawing > From Design.
Choose ISO, mm and a 1:1 scale, then click OK. Place the front view, add the top and side
views, then add the isometric view and the dimensions
### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="2155" height="1527" alt="EXP 6 2" src="https://github.com/user-attachments/assets/b8725be2-b56f-45fd-b7fe-5a7306ea3480" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
