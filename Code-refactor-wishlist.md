# Why refactor?

A partial refactor is necessary for the code to accept parent models with diverse origins and on arbitrary horizontal grids like the cubed sphere, the Lat-Lon-Cap, a pure lat-lon grid, and a uniform horizontal grid. In addition, an intelligent refactor will substantially simplify the code.

First we'll outline the desired flow of the code, and then break the refactoring needed into individual tasks.

# Desired code-flow

1. Preprocessing.
    * **Parse user specifications.** For example, specifications of the child grid in Lat-Lon coordinates must be 
    converted to grid indices.
    * **Load parent grids.**