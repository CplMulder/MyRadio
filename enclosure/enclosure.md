# MyRadio enclosure: design notes and handover

Last updated 2026-12-13. **Current design: `MyRadio_oak_v3.sc`.** A test print is in progress. After that comes machining in oak.

The enclosure folder isn't committed to git yet. Commit it only when the user asks, as its own question.

## Concept

- **Material:** solid oak, CNC-routed by the user with **Vectric VCarve Desktop** on a 3-axis machine. Everything must be **2.5D**: flat pocket floors, cut from one face or the other, with no undercuts.
- **Two parts:**
  - **TopOak:** a full 25 mm board with no facing. It holds everything.
  - **BackPlate:** from a second 25 mm board, finished to 16 mm stock: a 4 mm plate plus raised blocks.
- **Toolpaths:** the user projects faces to DXF from SolidCraft. Route: an empty sketch on the face, then `sketch.project {refs:[{face:[x,y,z], body}], construction:false}`, then `sketch.export_dxf {sketch, path, join:true, units:"mm"}`. This was tested on 2026-12-13 and gives closed polylines in mm. Don't export files unless the user asks. They print straight from SolidCraft and their slicer doesn't use STL.

## Coordinates

- **Axes:** x across the case (−33 … 33). y up the case in portrait, with 0 at the bottom (USB) edge and 142 at the top (switch) edge. z through the thickness, with 0 at the back face and 29 at the front face.
- **Joint between the parts:** z = 4.
- **Board:** occurrence 2, moved by `translate (27.75, 7, 22.7)` from its STEP position. The PCB covers x ±25 and y 13–99. Its front face is at z 22.7 and its back face at z 21.1. The glass front is at z 27, flush with the inside of the front wood.

## Overall

| | |
|---|---|
| Outside | 66 × 142 × 29 mm |
| Plan corners | R10 |
| Front edge | R5 round (TopOak) |
| Back edge | R3 round (BackPlate) |
| Front wood | 2 mm (over the screen, speaker and top of the cavity) |

## TopOak (z 4–29, volume 90,214.2 mm³)

**Cut from the back (joint) face.** Depths are measured from that face.

| Feature | Plan | Depth | Notes |
|---|---|---|---|
| Board cavity | 52 × 88, R3.5, centre (0, 56), y 12–100 | 23 | 1 mm clearance round the PCB; not fitted to the board's shape (the user's choice) |
| Spur pads (4) | (x 11 → wall, y 12 → 21.08), (x −11 → wall, same y), (x −9 → wall, y 91.28 → 100), (x 17.5 → wall, same y) | 18.7 (face at z 22.7) | stop 0.5 mm short of the glass; the top-right one stays clear of the mic hole |
| Board insert holes (4) | Ø4.8 at (±21, 17), (±21, 95) | 4.5 below the pad face | M3 inserts, 5.0 OD × 4, pressed in (0.2 under, like the case inserts); 1.8 mm of front wood left over them |
| Board insert lead-ins (4) | Ø5.1 at the same centres | 1 below the pad face | the insert sits centred before pressing |
| Speaker pocket | 40.2 × 28.2, R5.1, centre (0, 120.65) | 23 | press fit, speaker at z 17–27 |
| Speaker wire end recess | x 20 → 23.5, y 117.65 → 122.65 (5 wide, 3.4 into the wall) | 23 | middle of the speaker's right-hand end; widened after the test print (the 3.5 × 2.1 one pinched the wire); 1.3 mm of wood left to the insert hole at (25, 126) |
| Wire channel | x 7–15, y 99 → 107.5 | 3 | from the speaker pocket into the board cavity; speaker and switch wires |
| USB notch | x ±6.5, y 0 → 12 | 20.5 (to z 24.5) | outside corners rounded R3, flaring out to x ±9.5 at the edge; the block on BackPlate fills it below the plug |
| Case insert holes (4) | Ø4.7 at (±20, 7.5), (±25, 126) | 6.5 | M3 inserts, 4.91 OD × 6, **pressed in** (vice) |
| Case insert lead-ins (4) | Ø5.0 at the same centres | 1 | the insert sits centred in it before pressing (as in the Lvgl project's enclosure) |
| Switch flange pocket | x ±9.95, y 134 → 137.5 | 6 | 19.9 long for the 19.7 flange (+0.2), so it locates the switch. The two corners on the top-edge side need dog-bones in VCarve, or the bit's corner radius stops the flange seating |
| Switch lever slot | x ±3.5, y 137.4 → through the top edge | 4.9 | 3 mm lever + 3.5 travel + 0.5 clearance |

**Cut from the front face** (2 mm through):

| Feature | Plan |
|---|---|
| Window | 45.2 × 59.5, R3, centre (0, 58.83). Covers the touch area; the visible area is 43.6 × 58.05. The user adds the bevel with a profile toolpath. |
| Grille | 5 round-ended slots, 30 × 3, at x ±15, y 110.65, 115.65, 120.65, 125.65, 130.65 |
| Mic hole | Ø2 at (15, 94.5) |

The front is machined from both sides, so registration is needed when flipping it (dowel pins or the stock edges).

## BackPlate (z 0–16, volume 61,688.8 mm³)

- **Plate:** 4 mm (z 0–4) with an R3 round on the back edge.
- **Raised blocks:** the end blocks go up to **z 16** (the stock is 16 mm); the battery surround stops at **z 14**, flush with the battery top. Everything else is pocketed down to 4 mm.

| Feature | Plan | Notes |
|---|---|---|
| USB block | the notch outline less 0.1 mm (x ±6.4, with the R3.1 flare at the edge), y 0 → 12, top at **z 15.15** | leaves the plug opening at z 15.15–24.5 round the socket (z 17.7–21.1). Lowered 0.85 after the test print |
| Bottom fill | x ±25.7, y 12.3 → 26.5, R3.2 corners at the bottom | 1.85 mm under the USB socket, 2.6 mm under the RESET/BOOT buttons |
| Top fill | x −25.7 → 6.5 and x 15.5 → 25.7, y 87 → 99.7 | the gap at x 6.5–15.5 lines up with the wire channel |
| Battery surround | blocks round the bay up to z 14, leaving a 41 × 54 recess (x ±20.5, y 29 → 83), floor at z 4 | 0.5 mm round the battery; added after the test print (the open bay left 7 and 11.5 mm spare). Stops at z 14 so the plugs in the sockets along the long edges (lowest z 16.4) keep 2.4 mm+. The wire gap at x 6.5–15.5 carries on into the recess. Inside corners suit a 1/8" bit; a 1/4" bit's radius would foul the battery corners |
| Screw holes (4) | Ø3.4 at (±20, 7.5), (±25, 126) | Ø6.5 × 2 head recesses from the back; M3 pan head |

The fills sit 0.3 mm inside the cavity walls.

## Fits checked in the model

- **Interference:** none between the oak, the plate, the stand-in battery, speaker and switch, and all 1,083 bodies of the board model.
- **Lowest parts under the board:**

  | Part | Lowest point |
  |---|---|
  | Speaker socket (right edge, y 45–53) | z 16.4 |
  | 4-pin sockets (left y 43–53, right y 58–68 and 76–86) | z 17.7 |
  | Battery socket (left, y 32–40) | z 17.7 |
  | USB-C | z 17.85 |
  | Buttons | z 18.6 |

- **Battery:** 40 × 53 × 10 at z 4–14 in its recess, 0.5 mm clearance all round.
- **USB-C:** on the back of the PCB, **3.39 thick** (measured; LCDWIKI's STEP wrongly shows it mid-mount, 4.35 thick), so z 17.7–21.1, centre 19.4. Flush with the board edge.
- **Switch:** the lever sticks out 1.5 mm from the top edge and slides across. The body lies behind the speaker, below z 17. It's clamped by the back plate (glue optional); there are no screws, because the flange holes face sideways and can't be reached.
- **Speaker wire:** leaves the middle of one end (photo 2026-12-13). It runs up the end recess, behind the speaker, through the channel and the gap in the top fill, then into the battery bay. The board's speaker socket is on the right-hand edge.

## Stand-in bodies (model only, not parts to cut)

- `Battery_40x53x10`, `Speaker_40x28x10` and `SlideSwitch` are there for the interference checks.
- Hide or delete them before projecting toolpaths if they get in the way.

## Board facts (ES3C28P drawing and STEP)

- **PCB:** 50 × 86 × 1.6, R3.5 corners. 4 × Ø3.2 holes at 42 × 78 centres, 4 mm in from the edges.
- **Glass:** 50 × 69.2, starting 8.22 mm below the top edge, 4.3 mm in front of the PCB.
- **Visible area:** 43.6 × 58.05; touch area 45.2 × 59.45. The centre is about 2.83 mm above the board centre.
- **Mic:** at board x +15, 81.5 mm up from the bottom edge, with its hole on the front.
- **Drawing:** https://www.lcdwiki.com/res/ES3C28P/ES3C28P_Size.pdf
- **STEP:** `board_model/ES3C28P_3D.step` (mm, 1,083 bodies)

## SolidCraft working notes

- **App:** must be running (`solidcraft --control 7878`). The MCP server is in the user config with `--allow-path C:\Dev\Electronics\ESP32\MyRadio\enclosure`.
- **Opening a design:** `doc.open` runs on its own, not in a batch. `file.new {new_tab:true}` opens a fresh design without closing the current one.
- **`file.insert_step`:** ignores `translate`. Place the board with `occurrence.move {occurrence:2, translate, space:"world", move_grounded:true}`, then `component.activate {component:"root"}`.
- **Targets:** always pass `targets:["TopOak"]` or `["BackPlate"]` on cuts and joins.
- **Coincident faces:**
  - Start cuts 1 mm outside the face; sketch planes at z 3 for back-face cuts and z 30 or so for front cuts.
  - Start joins 0.5 mm inside the body.
  - A cut ending exactly on another face leaves a skin, so overshoot it.
- **`timeline.edit`:** works for extrude distances (`{"extent":{"distance":"22"}}`), box and cylinder sizes, and sketch planes (`{"plane.distance":"25.5"}`). Sketch geometry (circle positions) can't be edited this way, so delete and recreate those.
- **`timeline.delete`:** removes a feature but leaves its sketch behind. Delete the sketch too (it's a separate timeline id), or the clutter shows up in the view and in projections. Sketch names must be unique.
- **Crash:** the app crashed once (2026-12-13) on a batch that combined deleting sketches with `solid.fillet` on small edges after cuts. Since then, sketch deletes work fine. Round small corners with a box cut plus a cylinder join instead of `solid.fillet`.
- **`measure` of everything:** too large to read directly. It goes to a file; parse it with Python for the board's part positions.
- **Verifying:** before every step, calculate the expected volume and compare. Check openings with `view.pick` rays. Run `inspect.interference {bodies:[...], against:"*"}`.
- **Saving:** save after each verified step. Hide the sketches folder (`browser.visibility {visible:false, folder:"sketches"}`) before handing the view back.

## How the user wants to work (learned the hard way)

- **Show progress:** build quickly in batches with short progress lines. They watch the app live.
- **Ask, don't guess:** ask for the real dimensions of parts. Read their annotated screenshots carefully (they paste with Alt+V) before changing anything.
- **Keep it simple:** plain cavities and spurs for the board, not shapes fitted round every component. CNC-friendly shapes: straight channels and one depth per feature where possible.
- **Clean up:** don't leave old sketches behind after a change.
- **No unrequested files:** don't export STL or other files unless asked.

## History

Only v3 is kept; the earlier design files were deleted on 2026-12-13.

1. **2026-12-02:** a 3D-printed desk wedge. Abandoned.
2. **2026-12-13, oak v1:** two 25 mm halves, 72 × 156 × 50, with a USB socket on the back. Too thick, and the USB needed an extension lead.
3. **Oak v2:** 15 + 13 mm halves with tongue-and-groove lips. The lips were dropped as hard to machine. Splitting the thickness down the middle meant facing both boards.
4. **Oak v3** (`MyRadio_oak_v3.sc`, current): a full 25 mm front plus a back plate. Built against the real board STEP. Changes after it was built:
   - a USB block on the plate
   - spur pads
   - inserts
   - the front wood went 3 → 4 → 2 mm
   - speaker wire recess
   - top-edge switch
   - fill blocks behind the board
   - after the test print: wider speaker wire recess, 19.9 switch flange pocket, battery surround, USB block 0.85 lower, insert lead-ins (case and board), board insert holes Ø5.1 → Ø4.8

## Open items

- **USB-C opening:** on the test print the socket sat on the back plate's block, most likely because the board wasn't yet screwed to its pads (it drops about 1.7 mm). The block is now 0.85 lower to match the measured socket. Check again with the board screwed down.
- **Test print:** speaker wire, switch and battery fixed from it; the rest still to report.
- **Screw lengths:** not decided yet; confirm them on the test print.
- **Machining in oak:** pocket depths are in the tables above. The user adds the window bevel.
- **Photos:** add them to `README.md`, then commit and push. Ask the user first.
