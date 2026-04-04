General knowledge on how Yoshi's Island renders the 3D letters from the pause and game over screen.

Page is currently WIP and initially only serves as a general knowledge base but will be formatted into a proper page once that's done.

***

## Data

### General description

All the letters are prisms meaning they're two copies of a base shape connected by rectangles on the perimeters. As such, the game only stores the letters as a 2D vector image and turns them into a 3D model using a copy of this data and some width which is stored a (signed) byte in $08F176.

### Memory map

* $702AF6: Position for each node with rotation applied
* $702C0E: Index table for nodes, creates some sort of relationship between them
* $702D3A: Cross product of selected nodes

* $08F165: Entire code which renders a single letter
* $08F49A: Palette data / normal map
* $08F4AE: Pointers for each letter

## Code

The main code is handled at $08F165 which can be split into the following portions:
* $08F165: Code initialisation. Calculates the cosine and sine both normal and offset
* $08F1A9: Calculate palette. This takes the rotation data and affects the model's colours. Result has yet to be inspected in-depth
* $08F1D7: Calculate positions for the 3D model. The output consists of 2D nodes with the perspective applied.
* $08F28B: Generate mapping. Decompresses a table into another one (has yet to be figured out)
* $08F31E: Generate cross products. Gets the nodes from $702C0E, create vectors of X+0, X+1 and X+3 and calculate their cross product.
* $08F367: TBD
* $08F3EA: Plot the data. TBD