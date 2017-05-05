# Why refactor?

A partial refactor is necessary for the code to accept parent models with diverse origins and on arbitrary horizontal grids like the cubed sphere, the Lat-Lon-Cap, a pure lat-lon grid, and a uniform horizontal grid. In addition, an intelligent refactor will substantially simplify the code.

First we'll outline the desired flow of the code, and then break the refactoring needed into individual tasks.

# Desired code-flow

1. Preprocessing
    * Parse user specifications. For example, specifications of the child grid in Lat-Lon coordinates must be 
    converted to grid indices.
    * Load parent grids.
    * *Optional:* check for existence and correctness of parent model data, input directories, bathymetry, etc.

2. Generate child domain
    * Determine model domain indices from user-specified indices.
    * Snap the child model domain to a supergrid to permit flexible tiling schemes for parallel runs.
    * Cut or generate grid files for the child domain
    * Load and modify the child domain bathymetry by filing in unwanted channels and unconnected ocean
    * Determine the indices of open boundaries in the child domain.
    * Save bathymetry and grid files to file

3. Inpaint NaNs and interpolate parent model data
    * Interpolate parent model to find the initial condition
    * Interpolate vertical slices of the parent model over the duration of the intended child model run to find the open boundary conditions as function of time. This step must allow multiple interpolation methods depending on user-specification.

4. Extract tidal velocities at open boundary

# Things to do before the deep dive

- [ ] Write code to permit specification of boundaries in Lat/Lon.
- [ ] Put ASTE data into a standard NetCDF4 format that all parent models will have to fit into.
- [ ] Collect LLC horizontal grids and bathymetry files into a standard file structure.
