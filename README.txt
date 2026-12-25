SHOPFLOOR CNC – VERSION 10 UPDATE

Version 10 preserves the Version 8 calculators and adds a Thread Milling Calculator.

NEW IN VERSION 9
- Internal and external thread selections.
- Inch and millimeter input modes.
- Basic 60-degree thread pitch diameter estimate.
- Approximate radial thread depth.
- Estimated cutter centerline diameter and radius based on the entered thread mill cutting diameter.
- Unit-aware results.

FILES IN THIS UPDATE
- index.html
- sw.js

GITHUB UPDATE INSTRUCTIONS
1. Download and extract ShopFloor_CNC_V9_Update.zip.
2. Open your ShopFloor CNC GitHub repository.
3. Upload and replace index.html and sw.js.
4. Keep your existing manifest.json; do not delete it.
5. Commit the changes and wait for the GitHub Pages deployment to show a green check.
6. On your phone, refresh the live site. If the old version remains, clear the site's stored data in Chrome Site settings and reload.

IMPORTANT
The new calculator provides a basic geometry estimate only. It does not generate G-code and is not a substitute for CAM simulation, the thread mill manufacturer's data, thread class/tolerance calculations, or a verified setup. Confirm the exact diameter/compensation convention expected by your CAM software and Fanuc control. Simulate and prove out safely before machining.


VERSION 10 VALIDATION NOTE
- The uploaded Version 9 Thread Mill Calculator source already computes the expected basic-geometry result for 0.500 in major diameter, 13 TPI, and 0.250 in cutter: approximately 0.200 in centerline diameter and 0.100 in centerline radius.
- Version 10 bumps the visible version and service-worker cache so the live site can be forced to load the inspected source. No thread-mill formula was changed.
