# Grid
### User Experience
The grid is a 2D array of cells in which the user places [Gates](Gates), [IO](IO), and [Chips](Chips) and connects them with [Wire](Wire). The view of the grid can be zoomed in and out with the scroll wheel, and panned with middle mouse. Along each edge is a button that runs the length of the edge. When pressed, the user is prompted to enter a number in a dialog box. This number grows the grid by that many cells. Negative numbers shrink the grid.

### Implementation