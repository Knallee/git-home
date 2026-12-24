# To do

Tick a box by changing `[ ]` to `[x]`. All measurements go in `house-measurements.csv`, in mm.
Write `Y` in the `measured` column when a value is measured.

## Measure on this floor

- [ ] `wall_extension_outer_thickness`: outer walls of the extension, at one of its windows. Uses a calculated 225 mm for now.
- [ ] `opening_pantry_front_width`, `opening_pantry_front_height` and `opening_pantry_front_left`: the existing opening in the south wall of the extension. All three are estimates.

## Check

- [ ] `stair_wall_left` (1044): distance from the west wall to where the stair wall starts. Same number as `stair_width`, so check that it was not entered twice.
- [ ] End of the stair wall: the printed plan shows a short stub pointing north. If it exists, measure how far it sticks out and add a parameter.
- [ ] Outside of the extension: is it flush with the house on the north side too? The drawing assumes that it is.

## Decide

- [ ] Position of the new wall between bedroom and pantry (`bedroom_depth`). At 4111 it runs into the fourth window. Between 3580 and 3855 it fits between windows 3 and 4.
- [ ] Position and size of the new door between kitchen and pantry (`door_kitchen_pantry_...`).
- [ ] Have the wall between kitchen and extension checked before making the door opening: is it load-bearing, and does the municipality need a notification (anmälan)?

## Measure for the complete 3D model

- [ ] Indoor stairs: number of steps, height and depth of one step
- [ ] Steps at the front door: number of steps, height and depth of one step, total width and depth
- [ ] Extension floor: any step up or down from the dining room
- [ ] Height from the ground outside up to this floor
- [ ] Other floors, including basement and attic: a plan with measurements for each
- [ ] Thickness of the floors between the levels
- [ ] Roof: shape, slope or ridge height, and overhang

## Build in SolidCraft

- [ ] Import the latest measurements (109 parameters) and remove the old names
- [ ] Outer walls and inner walls
- [ ] Openings for windows and doors
- [ ] Floor and ceiling
- [ ] New wall and new door as separate parts, so they can be hidden
- [ ] Stairs
- [ ] Other floors
- [ ] Roof
