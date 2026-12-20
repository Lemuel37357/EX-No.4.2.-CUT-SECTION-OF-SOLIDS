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

### Step 1: Set Up Workspace and Sketch Plane
1. Launch Autodesk Fusion 360 and open a new design.
2. Select **Create Sketch** and choose the Front (XY) vertical plane for sketching the half-profile of the goblet.
3. Draw a vertical centerline along the axis of revolution.

![image](https://user-images.githubusercontent.com/113594316/198826239-a3d6ffd5-d409-46b0-ba88-3312e89e9834.png)

### Step 2: Draw the Base and Stem Profile
1. From the bottom origin along the centerline, draw the horizontal base line of length `1.366`.
2. Mark the base rim thickness of `0.148` and taper it inward toward the stem.
3. Draw the vertical stem wall up to a height of `1.501` with a stem radius of `0.123` from the centerline.

![image](https://user-images.githubusercontent.com/113594316/198826244-f377f387-16af-4f89-a57d-1808083ce178.png)

### Step 3: Construct the Curved Bowl Profile
1. From the top of the stem, draw the outer bowl arc of radius `R2.261` and the inner bowl arc of radius `R2.113`.
2. Position the arc center at a horizontal offset of `0.721` from the centerline and a vertical distance of `1.986` above the stem-bowl junction.
3. Connect the top rim with a thickness of `0.148` so the overall height of the profile is `3.520`.

![image](https://user-images.githubusercontent.com/113594316/198826250-0e2f4985-18d7-4a07-8b1e-9c9fab11ea41.png)

### Step 4: Inspect Dimensions and Finish Sketch
1. Use **Sketch Dimension** and **Inspect** to verify all dimensions (`3.520`, `1.501`, `1.986`, `0.721`, `0.148`, `1.366`, `0.123`, `R2.113`, and `R2.261`).
2. Trim any extra construction geometry so the profile forms a single closed loop.
3. Click **Finish Sketch** to finalize the 2D profile.

![image](https://user-images.githubusercontent.com/113594316/198826257-ccfcfd0c-040a-459e-bb9f-93c375f9177f.png)

### Step 5: Revolve to Create the 3D Solid Model
1. Select the **Revolve** tool from the **Create** menu.
2. Choose the closed 2D goblet profile and select the vertical centerline as the axis of revolution.
3. Set the angle to `360°` (Full) and Operation to **New Body**, then click **OK**.

![image](https://user-images.githubusercontent.com/113594316/198826270-d55912b8-0a02-4b36-acb2-02e9b4b328fd.png)

### Step 6: Create Cut Section and Orthographic Views
1. Open **Inspect -> Section Analysis** and select a vertical plane passing through the center axis to view the internal cut section of the solid.
2. Switch to the **Drawing** workspace (**From Design**) using the **ISO** standard template, place the Base View and Section View, add dimensions, and save the file.

![image](https://user-images.githubusercontent.com/113594316/198826282-7a4844a8-0cb2-4573-8940-9a60356b7d04.png)

## INPUT:


## OUTPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## RESULT:
Thus, the cut section for solid model is created.
