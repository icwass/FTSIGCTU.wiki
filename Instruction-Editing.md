The following commands are available while dragging an arm's instruction track number (i.e., grab the arm's number as if you want to renumber it, then press the given key).

* `A` or `D`: Shift this arm's entire instruction tape one cycle to the left or right, respectively
* `Shift + A` or `Shift + D`: Shift this arm's entire instruction tape one entire period to the left or right, respectively.
* `[`: Compact this arm's instruction tape, eliminating all space between instructions.
* `]`: Expand this arm's instruction tape by inserting an empty space between every instruction (even empty instructions).
* `F` (customizable): Select all instructions on this arm (in addition to whatever else is already selected).
* `R` (customizable): Unselect all instructions on this arm (leaving the rest of the selection still selected).
* `X` (customizable): Expand all *selected* Reset and Repeat instructions on this arm, replacing them with normal instructions. You must select them before dragging the arm's track, or else just use `F`.