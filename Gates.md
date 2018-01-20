# Gates


### User Experience
Each gate takes up a number of cells depending on its size, and will have some number in inputs and outputs. In reality, a gate is slightly smaller than its size to allow for wire placement.

### Implementation

#### Buffer
Size: **1×1**<br>
Truth Table:

A | Buffer
--- | ---
0 | 0
1 | 1

#### NOT
Size: **1×1**<br>
Truth Table:

A | NOT
--- | ---
0 | 1
1 | 0

#### OR
Size: **3×3**<br>
Truth Table:

A | B | NOT
--- | --- | ---
0 | 0 | 0
1 | 0 | 1
0 | 1 | 1
1 | 1 | 1

#### NOR
Size: **3×3**<br>
Truth Table:

A | B | NOT
--- | --- | ---
0 | 0 | 1
1 | 0 | 0
0 | 1 | 0
1 | 1 | 0

#### AND
Size: **3×3**<br>
Truth Table:

A | B | NOT
--- | --- | ---
0 | 0 | 0
1 | 0 | 0
0 | 1 | 0
1 | 1 | 1

#### NAND
Size: **3×3**<br>
Truth Table:

A | B | NOT
--- | --- | ---
0 | 0 | 1
1 | 0 | 1
0 | 1 | 1
1 | 1 | 0