# To do

Tick a box by changing `[ ]` to `[x]`. All measurements go in `house-measurements.csv`, in mm.
Write `Y` in the `measured` column when a value is measured.

## Measure on this floor

- [ ] `wall_extension_outer_thickness`: outer walls of the extension, at one of its windows. Uses a calculated 225 mm for now.
- [ ] `opening_pantry_front_width`, `opening_pantry_front_height` and `opening_pantry_front_left`: the existing opening in the south wall of the extension. All three are estimates.
- [ ] `floor_covering_thickness`: floor covering in the rooms. Uses an estimated 20 mm for now.

## Check

- [ ] `stair_wall_left` (1044): distance from the west wall to where the stair wall starts. Same number as `stair_width`, so check that it was not entered twice.
- [ ] End of the stair wall: the printed plan shows a short stub pointing north. If it exists, measure how far it sticks out and add a parameter.
- [ ] Kitchen wall towards the dining room: left + opening + right is 3833, but `kitchen_width` is 3801 (32 too much). The model uses `opening_kitchen_dining_left`.
- [ ] Stair window wall: left + window + right is 2734, but `landing_width` is 2760 (26 too little). The model uses `stair_window_left`.
- [ ] Kitchen window wall: left + window + right is 3819, but `kitchen_width` is 3801 (18 too much). The model uses `kitchen_window_left`.
- [ ] Outside of the extension: is it flush with the house on the north side too? The drawing assumes that it is.

## Decide

- [ ] Final position of the new wall between bedroom and pantry (`bedroom_depth`). At 4950 it is centered between windows 4 and 5. It fits between 4813 and 5086.
- [x] Position and size of the new opening between kitchen and pantry: 1000 wide, 100 from the front of the kitchen (`door_kitchen_pantry_...`).
- [ ] Have the wall between kitchen and extension checked before making the opening: is it load-bearing, what beam does a 1000 mm opening need, and does the municipality need a notification (anmälan)?
- [ ] Have the wall between kitchen and dining room checked before removing it: it is probably load-bearing (thick wall in the middle of the house). If it is, a beam is needed, and an `anmälan` to the municipality.
- [ ] Same check for the wall between hall and kitchen. Have all the removed walls judged together: with both gone, little is left to carry the floor above in the middle of the house.
- [ ] Same check for the wider opening between living room and dining room (longer lintel).
- [ ] Gas stove: have a certified gas installer check the position next to the pantry wall and the distance to the brick, the wall and the hood (`hood_above_stove`).
- [ ] Cooking hood: extraction to the outside or recirculation. With extraction and the wood stove in the house, ask the chimney sweep about air supply.
- [ ] Dishwasher: check in its manual that a 145 mm skirting board and a hidden front of this size and weight work, and that the door can open past the skirting board.
- [ ] Weight of the concrete worktops (about 200 kg for the kitchen, 160 kg for the island): cast in parts or in place, and check that the floor is fine with it.
- [ ] Patio door in the old entrance: exterior door with safety glass and a lock. Decide if it opens outwards or inwards, and if it must lock from the outside (is it still used as an entrance?).
- [ ] Frame for the double doors: the opening (1180 x 2290) only has room for the doors and 5 mm gaps. Make it larger if a frame goes inside it.

## Measure for the complete 3D model

- [ ] Indoor stairs: number of steps, height and depth of one step
- [ ] Steps at the front door: number of steps, height and depth of one step, total width and depth
- [ ] Extension floor: any step up or down from the dining room
- [ ] Height from the ground outside up to this floor
- [ ] Other floors, including basement and attic: a plan with measurements for each
- [ ] Thickness of the floors between the levels
- [ ] Roof: shape, slope or ridge height, and overhang

## Build in SolidCraft

- [x] Import the latest measurements (183 parameters) and remove the old names
- [x] Outer walls and inner walls
- [x] Openings for windows and doors
- [x] Floor covering, one part per room
- [x] Brick on the original house and red horizontal wood panel on the extension (in renders they follow the parameters; the images in the normal view must be remade if a wall, window or door changes; the same goes for the tiles and the kitchen brick)
- [x] Planned kitchen, island, display cabinet, stove, cooking hood, brick wall and patio door (one timeline folder each; all sizes are parameters)
- [x] Tiles in hall, kitchen and pantry
- [ ] Choose an appearance for the other floors
- [ ] Ceiling
- [ ] Stair opening in the floor: replace the temporary part `Floor stairs`
- [x] New wall as a separate part, and new door as a timeline step that can be suppressed
- [x] Planned: open hall, kitchen and dining room, wider centered opening to the living room (the timeline steps that start with `Planned:` can be suppressed)
- [x] Double doors between living room and dining room, linked from `house-parts` (angles: `door_a_angle`, `door_b_angle`; open a first, close it last)
- [ ] Stairs
- [ ] Other floors
- [ ] Roof
