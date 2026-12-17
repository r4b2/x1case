# interim_stand_shoe

![preview](preview.png)
![profile](profile.png)

One-piece interim stand for the bare lid and board: two shoes joined by a vertical VESA 100 plate, so an arm carries the whole assembly. The model is plain coordinates, not parametric, and is not tied to `x1case.scad`.

| File | What |
|---|---|
| `stand_shoe.stl` | the part, ready to print |
| `solidcraft.json` | SolidCraft batch that rebuilds it (`batch` with `path`) |
| `profile.png`, `preview.png` | side profile and iso view |
| `stand_shoe.3mf` | same part standing on its base, centred on the 256 mm bed, ready to open in Bambu Studio (`print.png` shows it) |
| `stand_shoe_petg_hf.json` | Bambu Studio process preset for it (inherits 0.20mm Standard @BBL P2S) |
| `stand_shoe_portrait.stl`, `.3mf`, `solidcraft_portrait.json` | portrait variant (below), same layout as the files above |
| `profile_portrait.png`, `preview_portrait.png` | its side profile and back view (OpenSCAD renders of the STL) |

## Design

- Two shoes, 30 mm each, 80 mm gap, 140 mm outside. Each has a lid slot and a board slot, both leaning back 12° (slot 7.6 mm, 21 mm channel, board slot 8.6 mm, 4 mm walls, 50 mm board walls).
- A vertical plate joins the shoes: 10 mm thick, 130 mm tall, 140 mm wide, x = 79..89 mm. An arm's VESA plate sits flat on the back face at x = 89. The plate is behind the leaning board, so it clears the 10 mm heatsink by 5.6 mm at the top.
- The front wall runs straight down along its lean to the base, with no front foot. A solid web fills the space between each board rear wall and the plate, up to y = 56.7 mm. There is no base tail: the arm carries the weight.
- VESA 100: four M4 heat-set inserts at y = 20 / 120 and z = 20 / 120, pressed in from the back face (hole d 5.7, 8.5 deep, 1.5 mm of plate stays in front).
- Size 97 x 130 x 140 mm, volume 346 094 mm³, one body.
- Print standing on the base, no supports. PETG-HF, 5 walls, 40 % gyroid or less (the web is solid), 0.2 mm layers.
- Strength is a hand estimate: 5 kg design load about 70 mm in front of the plate gives about 3.4 N·m. Inserts see about 17 N pull and 12 N shear each, the plate section above the web about 1 MPa across layers. Not checked by FEA or a print.

## Portrait variant

![portrait profile](profile_portrait.png)
![portrait preview](preview_portrait.png)

For testing in portrait: the plate stays where it is, and the lid and board turn 90° together (the eDP cable ties them) and stand on their short edges. The part is the same except for one change: the board slot is 14 mm instead of 8.6 mm (1 mm board, 1 mm chip side, 0.6 mm fit, 10 mm heatsink, 1.4 mm spare). In portrait the slot and its 50 mm rear wall sit at the board's short end, where a blower and the start of a fin stack stand about 10 mm off the board; the 8.6 mm slot only cleared the 6 mm coils. The board's rear wall, the web and the plate move back 5.52 mm with it (5.4 mm across the 12° lean), so the plate still clears the heatsink by 5.6 mm at its top.

- Push the lid's hinge edge against one end of the part: the board (138 mm wide, its fin edge about 4 mm from the hinge edge) then sits on both shoes, and the lid's centre (124 mm from the hinge edge) stays between them. The lower hinge stub sits 44 mm up, above the 20 mm front wall.
- The lid's centre of gravity rises to about 180 mm, but the lean moves it back towards the plate, so the arm sees less torque than in landscape.
- Size 102.5 x 130 x 140 mm, volume 347 086 mm³, one body. Print it like the landscape part, with the same preset.
- Not checked: what sits on the board's last 50 mm, or whether the blower housing reaches past the board outline into the slot floor.

## Printing (Bambu Studio, P2S 0.4 mm, Bambu PETG HF)

1. Import `stand_shoe_petg_hf.json` once: File > Import > Import Configs.
2. Open `stand_shoe.3mf`, pick printer "Bambu Lab P2S 0.4 nozzle", filament "Bambu PETG HF", process "stand shoe PETG-HF".
3. Preset changes from 0.20mm Standard: 6 walls (was 2), Arachne, thin walls on, 12 % gyroid (was 15 % grid), 4 bottom layers (was 3), back seam, 5 mm outer brim, no supports. The filament preset's own temperature (245 °C) and fan (30 %) stay.
4. Dry the filament first. Check the layer preview: no gaps in the 4 mm slot walls, no supports, web top closed.
