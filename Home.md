# FTSIGCTU
![FTSIGCTU logo](https://i.imgur.com/cGDdODj.png)

A mod for Opus Magnum that adds Quality-of-Life features.

For a ~~comprehensive~~ list of features, visit the pages in the sidebar.


<!---OLD WIKI CONTENTS--->

<!---# Features--->

<!---## Improved Footprint Viewing--->

<!---### Accessibility Setting: Easier-to-see Hexes--->

<!---A mod setting can configure whether to draw the solution's footprint with thicker lines.--->

<!---![standard hex drawing](https://i.imgur.com/RyhKUmu.png) --->
<!---![thicker hex drawing](https://i.imgur.com/mw2U4q4.png) --->

<!---### Collision Color-Coding--->

<!---Another mod setting can configure whether to color-code the footprint hexes:--->
<!---* Green hexes indicate where an atom would have collided with a theoretical stationary arm base.--->
<!---* Blue hexes indicate where an atom would collide with a theoretical stationary atom but NOT an arm base.--->
<!---* Yellow hexes indicate area covered by a swinging arm.--->
<!---* Red hexes indicate area covered only by a glyph.--->
<!---* Blue hexes with a gripper symbol indicate the location of a chamber wall. They have the same collision size as arm bases in the original game, but they can collide with empty grippers.--->

<!---![colored hex drawing](https://i.imgur.com/PFuLNAr.png) --->
<!---![chamber wall example](https://i.imgur.com/PQFsU4Q.png) --->

<!---The colored hexes are stored as images in the mod's Content folder, so they can be modified by the user or another mod if different colors or icons are desired.--->

<!---Additionally, this mod setting is compatible with the previous mod setting.--->

<!---![thicker colored hex drawing](https://i.imgur.com/Fhejv8Q.png) --->

<!---### View Previous Area--->

<!---Similar to how pressing '1' can show ghost atoms, pressing '2' (or toggling with 'P') will now show the area used when you last stopped the transmutation engine.--->

<!---![show previous area](https://i.imgur.com/Csg6jMl.png) --->

<!---## Improved Simulation Viewing--->

<!---### Fast-forward to Hex--->

<!---Using Alt + Left Mouse on a board hex will fast-forward the simulation until that hex is included in the area footprint (or until the simulation is paused or stopped). Holding Alt will show which hex will be selected when clicked, and if clicked, that hex will pulse while the simulation is fast-forwarding.--->

<!---![fast-forward hover](https://i.imgur.com/BOoWfCG.png) --->
<!---![fast-forward click](https://i.imgur.com/XkJcoNy.png) --->

<!---## Improved Programming Panel--->

<!---### More Metrics on Display--->
<!---Use '6' and SHIFT + '6' to cycle forwards or backwards through different metrics while editing a solution.--->
<!---Use CTRL + '6' to jump back to the default display.--->

<!---| Metric 1 | Metric 2 | Metric 3 | Metric 4 | Comment |--->
<!---| ---| ---| ---| ---| ---|--->
<!---| PRODUCTS  | COST  | CYCLES  | AREA (INSTRUCTIONS) | The default display. INSTRUCTIONS is shown in Production Puzzles |--->
<!---| LATENCY   | SUM   | SUM4    | INSTRUCTIONS (AREA) | AREA is shown in Production Puzzles |--->
<!---| OVERLAPS  | TRACK | HEIGHT  | WIDTH               | (OVERLAPS is currently not implemented. Coming soon!)  |--->
<!---| PERIOD    | ----  | VTG I   | ASSM I              | |--->
<!---| BLUEPRINT | ----  | ARMS    | GRIPPERS            | |--->

<!---There are metal tabs in-game that indicate which row is on display. --->

<!---Additionally, a mod setting can configure whether the Cost metric is displayed as "Cost" or "Gold". --->

<!--- Note about metric definitions: --->
<!--- * LATENCY is the number of cycles until every output has accepted at least 1 product. --->
<!--- * SUM is equal to (COST + CYCLES + X), where X = AREA on Research puzzles and X = INSTRUCTIONS on Production puzzles. --->
<!--- * SUM4 is equal to (COST + CYCLES + AREA + INSTRUCTIONS). --->
<!---* OVERLAPS is equal to --->
<!--- * TRACK is equal to the total number of track hexes. --->
<!--- * HEIGHT is equal to height of the solution in hexes. --->
<!--- * WIDTH is equal to the width of the solution in hexes. --->
<!--- * PERIOD is equal to the length of the program tape's period. --->
<!---* Empty cell --->
<!--- * VTG I (short for VINTAGE INSTRUCTIONS) is equal to the number of instructions that are not Grabs, Drops, Rotates or Period-Overrides. --->
<!--- * ASSM I (short for ASSEMBLY INSTRUCTIONS) is equal to the number of instructions before the program is compiled. Notably, each Reset, Repeat and Period-Override is worth *one* instruction. --->
<!--- * BLUEPRINT is equal to the AREA of the solution before the simulation begins. --->
<!---* Empty cell --->
<!--- * ARMS is equal to the total number of arm bases. This includes Van Berlo's Wheel. --->
<!--- * GRIPPERS is equal to the total number of grippers. Hex arms have six grippers, while Van Berlo's Wheel has none. --->


<!--- ## Improved Zoom Function --->
<!--- Use 'Ctrl + Scroll Wheel' or use 'Ctrl + .' and 'Ctrl + ,' to zoom the camera.  --->

<!--- ## Adjustable Simulation Speed --->
<!--- Use the new slider on the program panel to adjust the simulation speed to anything between 0.1x and 100x. --->

<!--- ## Ability to Hide the Program Panel --->
<!--- Use '5' to hide the program panel, just like how '4' hides the parts tray. --->

<!--- ### Quickly Move to Home Positions --->
<!--- Use BUTTON to center the camera on the origin hex at the default zoom level, and use BUTTON and BUTTON to move to the start and the end of the program tape. --->

<!--- ### Adjustable Simulation Speed --->

<!---## Improved Gif Recorder --->

<!---### More Robust --->
<!---Solutions that have no program tape can now be recorded. No need for file-editing! --->

<!---### Quickly scale the Start or Stop cycle --->
<!---Use SHIFT + F1 and SHIFT + F3 to integer-divide the Start and Stop cycle numbers by a factor of 10. --->

<!---Similarly, SHIFT + F2 and SHIFT + F4 multiply the Start and Stop cycle numbers by a factor of 10. --->

<!--- ### Custom Metrics --->
<!--- Use '6' to cycle through which metrics are included in the resulting gif. --->

<!--- ### Pan and Zoom the Recording --->
<!--- Use BUTTON to pan and zoom the camera so you can focus on a specific part of your machine. --->
<!--- Or, use BUTTON to return to the default view. --->


