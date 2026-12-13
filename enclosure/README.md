# MyRadio enclosure

A solid oak case for the MyRadio internet radio (LCDWIKI 2.8" ESP32-S3 board, ES3C28P), designed
in SolidCraft and cut on a CNC router with Vectric VCarve Desktop.

<!-- Photos go here once the case is printed / machined -->

## The design

- **Size:** 66 × 142 × 29 mm, portrait, with R10 corners all round, an R5 round on the front edge and an R3 round on the back edge.
- **Two parts:**
  - **Front** from a full 25 mm oak board, with nothing faced off. It holds everything: screen, board, speaker, battery and switch. The wood in front of the screen is 2 mm.
  - **Back plate** cut from a second board: a 4 mm plate with raised blocks (16 mm overall) that fill the space behind the board, apart from the battery bay.
- **Screen:** a 45.2 × 59.5 window over the display. The glass sits flush against the inside of the front.
- **Speaker:** above the screen, press-fit in a rounded pocket behind 5 grille slots.
- **USB-C:** straight into the board's own socket through the bottom edge. Nothing comes out of the back, so it lies flat.
- **Power switch:** a mini slide switch on the top edge, sliding side to side.
- **Battery:** a 40 × 53 × 10 LiPo in a snug recess in the back plate, behind the board.
- **Fixings:** M3 threaded inserts: 4 hold the board, and 4 hold the back plate, which is screwed on from behind.

Everything is cut from one side or the other (2.5D), so it can be machined on a 3-axis router.

## Parts

| Qty | Part | Notes |
|---|---|---|
| 1 | LCDWIKI ES3C28P 2.8" ESP32-S3 board | |
| 1 | Speaker 40 × 28 × 10 mm, R5 corners | press fit; wire leaves the middle of one end |
| 1 | LiPo 40 × 53 × 10 mm | sits in its own recess in the back plate, 0.5 mm all round |
| 1 | Mini slide switch | flange 19.7 × 5.7 × 0.4, body 10.6 × 5.8 × 7.2, lever 3 × 3 × 6, travel 3.5 |
| 4 | M3 insert, OD 4.91 × 6 mm | case joining, pressed into Ø4.7 holes |
| 4 | M3 insert, OD 5.0 × 4 mm | board mounting, pressed into Ø4.8 holes |
| 4 | M3 pan head screw | back plate to case |
| 4 | M3 pan head screw | board to its inserts |

## Files

| File | What |
|---|---|
| `MyRadio_oak_v3.sc` | **The current design** (SolidCraft), with the board's 3D model in place |
| `board_model/ES3C28P_3D.step` | the board's official 3D model ([LCDWIKI](https://www.lcdwiki.com/res/ES3C28P/ES3C28P_3D.zip)) |
| `enclosure.md` | full design notes: dimensions, depths, machining and the design history |

## Making it

- **Toolpaths:** each face is projected to a 2D vector in SolidCraft and exported as DXF for VCarve. `enclosure.md` lists every pocket and its depth.
- **Test print:** print the front with its front face on the bed, and the back plate flat side down. No supports are needed.
