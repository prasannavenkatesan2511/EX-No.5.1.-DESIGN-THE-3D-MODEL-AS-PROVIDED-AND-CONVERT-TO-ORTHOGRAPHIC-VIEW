# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE: 12\11\26

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### PROCEDURE

**STEP-1: Initialize Workspace and Open New File**
Launch Autodesk Fusion 360 on your system. Navigate to the top-left File menu and click on New Design (or use the shortcut Ctrl + N) to open a clean parametric workspace.

**STEP-2: Select Sketch Plane and Activate Sketch Mode**
Under the Solid tab in the top ribbon, click on the Create Sketch icon. Select the appropriate reference plane (XY/Top, XZ/Front, or YZ/Right) depending on the primary orientation of the component to establish the sketch grid normal to your viewpoint.

**STEP-3: Construct the 2D Profile and Finalize the Sketch**
1. Use geometric creation tools such as Line (L), Circle (C), and Rectangle (R) from the Create menu to draw the outline matching the provided dimensions.
2. Refine the geometry using the Trim tool (T) to remove excess, overlapping segments, and apply constraints (Tangency, Concentricity, Coincidence) and driving dimensions using the Sketch Dimension tool (D) to ensure the profile is fully constrained.
3. Click the green checkmark icon labeled Finish Sketch in the upper-right corner or on the Sketch Palette to exit the 2D drafting mode and return to the 3D design workspace.

**STEP-4: Extrude Profile to Generate the 3D Solid Model**
Select the Extrude tool (E) from the Create panel under the Solid tab. Pick the closed planar profile created in the previous step, define the extrusion direction (One Side, Two Sides, or Symmetric), specify the target depth/thickness as per the drawing requirements, set the operation to New Body, and click OK to generate the solid 3D component.

**STEP-5: Save the Design and Switch to Drawing Workspace**
Save the active 3D model (Ctrl + S) with a designated file name so Fusion 360 can link it parametrically to a drawing. Click on the Design workspace dropdown in the top-left corner and select Drawing > From Design. In the dialog box, set the drafting standard to ISO, select your desired sheet size (such as A4 or A3), and click OK to launch the drawing sheet.

**STEP-6: Place Base View and Generate Orthographic Projections**
1. Under the Drawing tab, select the Base View tool (B). Set the desired orientation (typically Front or Top view), specify the drawing scale, choose the display style (Visible Edges or Visible with Hidden Edges), and click to place the primary reference view onto the sheet.
2. Select the Projected View tool (P), click on the placed Base View, and move the cursor horizontally, vertically, and diagonally to automatically generate the standard orthographic projections (Top view, Side view, and Isometric view). Click to place each view on the sheet, press Enter to confirm, and add essential dimensions and title block details as required.

### SKETCH:
<img width="1066" height="750" alt="ex 5 1 drawing" src="https://github.com/user-attachments/assets/d4717c28-5ae7-4311-8f8f-17ed539f1fff" />


### OUTPUT
<img width="1153" height="772" alt="Screenshot 2026-11-29 203738" src="https://github.com/user-attachments/assets/b1f10cb0-e37d-4fc4-a9a6-d59fffc7e095" />


### RESULT
Thus, the given 3D is converted into orthographic view

