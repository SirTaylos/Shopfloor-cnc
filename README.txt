SHOPFLOOR CNC — VERSION 7 UPDATE

Included:
- index.html (Version 7 with Bolt Circle Calculator)
- sw.js (Version 7 service-worker cache)

NEW FEATURE — BOLT CIRCLE CALCULATOR:
- Enter center X and Y coordinates
- Enter bolt circle diameter and number of holes (1–360)
- Set the starting angle
- Choose clockwise or counterclockwise hole order
- View each hole's angle and X/Y coordinates
- Copy the coordinate table

INSTALL:
1. Extract this ZIP.
2. In your existing GitHub repository, upload/replace index.html and sw.js.
3. Commit the changes.
4. Keep your existing manifest.json; do not delete it.
5. Close the installed ShopFloor CNC app fully, then reopen it after the new
   service worker activates. If it still shows the old version, refresh the
   website in Chrome and reopen the installed app.

IMPORTANT:
Coordinates are mathematical results, not a complete CNC program. Confirm
units, work offset, datum, orientation, hole count, drawing dimensions, and
machine setup before machining. Check the first-hole angle and direction.
Verify the coordinates independently before cutting production parts.
