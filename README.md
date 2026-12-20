# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### Step 1: Study the Given Drawing and Set Up Workspace
1. Launch Autodesk Fusion 360 and create a new design.
2. Set the document units to millimeters (mm).
3. Carefully examine the given drawing to identify the base profile, stepped/cylindrical features, internal bores, and the cutting plane location.

### Step 2: Create the 2D Base Sketch
1. Select the appropriate sketch plane (Top / XZ Plane) and click **Create Sketch**.
2. Draw the outer base profile and reference centerlines using **Line**, **Circle**, and **Arc** tools.
3. Apply **Sketch Dimension** and geometric constraints (Concentric, Tangent, Symmetric) to fully define the sketch.
4. Click **Finish Sketch**.

### Step 3: Build the 3D Solid Model
1. Activate the **Extrude** tool and select the base profile to extrude it to the required thickness.
2. Create additional sketches on the top or side faces for raised bosses, ribs, or cylindrical features, and use **Extrude** (Join) or **Revolve** as required by the geometry.
3. Sketch the internal holes or bores and use **Extrude** with the **Cut** operation to create through-holes or stepped bores.
4. Apply any required **Fillet** or **Chamfer** features to finish the solid model.

### Step 4: Create the Cut Section of the Solid
1. Open the **Inspect** menu and select **Section Analysis**.
2. Select the planar face or origin plane corresponding to the cutting plane shown in the drawing.
3. Adjust the cut plane offset if needed to reveal the internal features, then click **OK** to view the sectioned solid.

### Step 5: Generate Orthographic and Sectional Drawing Views
1. Switch to the **Drawing** workspace (**From Design**) and choose the **ISO** standard template.
2. Place the **Base View** (Front View) and project the **Top View** and **Isometric View**.
3. Use the **Section View** tool to define the cutting line across the parent view and place the hatched **Sectional View**.
4. Add centerlines, overall and feature dimensions, and complete the title block, then save the file.

## INPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## OUTPUT:


## RESULT:
Thus, the cut section for solid model is created.


