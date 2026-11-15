# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.
# DATE:19/10/2026

## AIM
 To create a 3D model from given orthographic projection."
Detailed Explanation: The primary objective of this lab exercise is to convert 2D orthographic engineering drawings—such as the Front View, Top View, and Side View—into a complete, accurate 3D solid model using computer-aided design software.
Through this process, designers learn how to sketch 2D profiles based on structural blueprint and transform them into functional 3D parts using tools like extrusion.
 
## REQUIREMENTS
1.Autodesk Fusion 360: The core cloud-based Computer-Aided Design (CAD) software utilized for sketching, 3D modeling, and engineering design.
2.Windows 10: The minimum required operating system environment needed to run the Fusion 360 application smoothly and reliably.
3.16 GB of RAM: High-performance memory capacity required to handle complex 3D graphics and rendering operations (integrated graphics with 1 GB VRAM or more is strongly recommended).
4.Internet Connection: A stable broadband connection with a download speed of 2.5 Mbps or faster, and an upload speed of 500 Kbps or faster to support cloud saving and workspace syncing.
 
 ## PROCEDURE
 LINE (Centerlines, tangents, offsets)
 <img width="937" height="675" alt="image" src="https://github.com/user-attachments/assets/4547a19f-b589-4a2f-8bc5-7eb54d323502" />

CIRCLE (Center-Radius)
<img width="1145" height="690" alt="image" src="https://github.com/user-attachments/assets/a12c1ea6-3f99-4264-a9e7-c4a3f1e0a34e" />

OFFSET / PARALLEL LINE
FILLET (Tangent arcs)
<img width="1082" height="627" alt="image" src="https://github.com/user-attachments/assets/66e4cfea-71c8-480a-8fb6-4848ebabc22a" />

TRIM (Cleaning unwanted lines)
ARRAY / POLAR ARRAY (Slot creation)

Step 1: Set Up Reference Axes & Base Grid
1. Draw primary vertical and horizontal centerline axes intersecting at the origin (0, 0).
2. Offset the main vertical centerline to the left and right by 50\text{ mm} to establish parallel centerlines at x = -50 and x = +50.
3. Offset the main horizontal centerline up and down by 60\text{ mm} to establish horizontal lines at y = +60 and y = -60.
4. Mark the 6 outer hole centers:
Top-left: (-50, 60)
Top-right: (50, 60)
Middle-left: (-70, 0) (offset 20\text{ mm} further left from x = -50)
Middle-right: (70, 0) (offset 20\text{ mm} further right from x = +50)
Bottom-left: (-50, -60)
Bottom-right: (50, -60)
<img width="892" height="790" alt="image" src="https://github.com/user-attachments/assets/c18ca869-4d1e-4a37-b0ee-e7c66b092d7d" />

Step 2: Draw Central Geometry
1. From center origin (0, 0):
Draw the innermost circle with radius R16. Draw concentric reference circles with radii R21, R32, and R40.
2. Construct the central web pattern:
Draw vertical parallel offset lines at x = \pm 3 (total gap width 6\text{ mm}) through the center.
Construct 6 radial slots/spokes within the annular region between R21 and R32.
<img width="541" height="453" alt="WhatsApp Image 2026-11-15 at 8 35 21 PM" src="https://github.com/user-attachments/assets/1f6b473a-6ed9-4cc4-8959-4d72dcff6736" />

Step 3: Construct Outer Circular Features
1. Hole Circles: Draw circles of radius R15 at all 6 outer center points.
2. Outer Bosses:
At top-left (-50, 60), top-right (50, 60), bottom-left (-50, -60), and bottom-right (50, -60), draw outer arcs of radius R21.
At middle-left (-70, 0) and middle-right (70, 0), draw outer concentric circles of radius R20.
<img width="920" height="755" alt="image" src="https://github.com/user-attachments/assets/0e0692af-0537-4ea5-93b5-67eec19dde00" />

Step 4: Connect Tangent Lines & Fillets
1. Outer Straight Tangents: Draw straight line segments tangent to the outer arcs connecting:
Top-left arc (R21) to middle-left arc (R20).
Bottom-left arc (R21) to middle-left arc (R20).
Top-right arc (R21) to middle-right arc (R20).
Bottom-right arc (R21) to middle-right arc (R20).
2. Top & Bottom Inner Fillets:
Create Internal tangent fillets of radius R20 connecting the top-left arc (R21) and top-right arc (R21), resting smoothly against the central R40 boundary.
Create identical R20 internal fillets at the bottom connecting the bottom-left arc (R21) and bottom-right arc (R21).
Step 5: Final Cleanup & Dimensioning
1. Trim all overlapping construction geometry to leave a clean outer boundary and inner features.
2. Apply centerlines, dimensions, hatch/shading, and radius annotations matching the technical drawing.
 
 ## SKETCH
 ![image](https://user-images.githubusercontent.com/113594316/198233336-dd9f5c19-481b-486a-928a-99c32a732f89.png)

 ## OUTPUT
 <img width="971" height="759" alt="Screenshot 2026-10-20 112353" src="https://github.com/user-attachments/assets/aeb87029-7380-47a9-adc5-60bdfd715b0c" />
  <img width="1023" height="710" alt="Screenshot 2026-10-20 130711" src="https://github.com/user-attachments/assets/fe0fe6d0-d28b-4336-b03e-1fcb7dd93636" />

 ## RESULT
 Thus, the given 2D sketch was successfully designed and drafted using Autodesk Fusion 360 software. The required arcs, internal fillets, and connecting curves were created with the specified dimensions and radii. All overlapping construction geometries were trimmed to obtain a clean and accurate final sketch. Centerlines, dimensions, radius annotations, and shading were also applied to improve the clarity and appearance of the drawing.

Finally, the completed sketch was checked for proper alignment, accuracy, and dimensional consistency. Hence, the given 2D sketch was successfully completed using Fusion 360.
<img width="649" height="482" alt="WhatsApp Image 2026-11-15 at 8 43 59 PM" src="https://github.com/user-attachments/assets/34f38711-fe86-40bb-96dc-e960855a0aae" />
