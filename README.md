EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION


AIM:
To create a 3D model from given orthographic projection.

REQUIREMENTS:
 * Autodesk Fusion 360
 * Windows 10
 * 16 GB of RAM (integrated graphics recommend 1 GB or more)
 * 2.5 Mbps or faster download; 500 Kbps or faster upload

PROCEDURE:

 * Open Autodesk Fusion 360, create a new design file (Ctrl + N), verify that the document units are set to Millimeter (mm) under Document Settings, and select the Create Sketch icon.
<img width="477" height="691" alt="Screenshot 2026-11-18 091325" src="https://github.com/user-attachments/assets/8b1b5b35-d4b8-452a-ad00-908f75f21f07" />


 * Select the XY (Top) Plane for sketching the base flange profile.

 * Use sketching features (Center to Center Slot and Center Diameter Circle) to draw the base slot with a center-to-center distance of 300 mm, outer radius R60 mm (total length 420 mm), and two inner through-holes of diameter Ø40 mm at the centers.
<img width="532" height="297" alt="Screenshot 2026-11-18 091413" src="https://github.com/user-attachments/assets/a04d0fdd-3083-4360-adf7-06cf12c61b9e" />


 * Use sketch modifying features (Trim, Mirror, Dimension, and Constraints) to refine and fully constrain the base flange geometry.
<img width="468" height="237" alt="Screenshot 2026-11-18 091429" src="https://github.com/user-attachments/assets/f549c0ee-2b4c-432e-895e-eedc07cd76e1" />


 * Use the Inspect (Measure) feature to verify the dimensions of the base sketch (420 mm overall length, 300 mm center distance, R60 mm, and Ø40 mm holes).

 * After finishing the sketch, use the Finish Sketch option to finalize the base sketch.
<img width="467" height="151" alt="Screenshot 2026-11-26 194847" src="https://github.com/user-attachments/assets/3cc30c6e-3128-4b2c-8dfd-85a39105bc19" />


 * Use the Extrude option (E) to convert the base sketch into a 3D solid flange by extruding it upwards to the required thickness (New Body).
<img width="487" height="630" alt="Screenshot 2026-11-18 091554" src="https://github.com/user-attachments/assets/fbc30374-1d19-4758-8e19-0cdca4a58aa7" />


 * Select the Create Sketch icon again, choose the XZ (Front) Plane, and use Center Point Arc and Line tools to draw the central semi-circular arch of radius R110 mm (height 110 mm). Click Finish Sketch and use Extrude (Symmetric, whole length 150 mm, Join operation) to create the central arched body.

 * Create a sketch on the front vertical face of the arched block, draw a centered 2-Point Rectangle of width 120 mm and height 60 mm from the bottom edge, click Finish Sketch, and use Extrude (All, Cut operation) to form the inner rectangular slot.

 * Construct an Offset Plane at 110 mm above the XY (Top) Plane, sketch a Ø20 mm circle at the origin, click Finish Sketch, and use Extrude (Cut operation) downwards into the inner slot to create the top central hole.


OUTPUT:
<img width="833" height="543" alt="image" src="https://github.com/user-attachments/assets/f84db8f9-d3ca-4684-9011-7c7cfcc0a3e8" />




RESULT:
![Uploading Screenshot 2026-12-02 103504.png…]()

Thus, 3D model is created from orthographic projection.

