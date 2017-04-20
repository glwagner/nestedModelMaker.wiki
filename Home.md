Welcome to the nestedModelMaker wiki! We're mostly using this as a todo list right now.

# Todo
* Unify methods of open boundary condition interpolation and initial condition interpolation.
* Decide on a sensible standard format for storing the parent model data and grids.
* Automate saving of input "data" files; in particular data.exch2
* Rewrite (much of) the code to handle manipulations on face 3.
* Write a small routine that allows the user to specify the child grid by defining a lat-lon box, rather than requiring the user to specify indices in the parent model.
* Write some routines that evaluate numerics-critical diagnostics of the open boundary conditions and initial condition (for example: heat, salt, and mass fluxes, horizontal divergences, vertical buoyancy gradients, initial CFL and diffusion conditions, ageostrophic velocities...)
* Write routines that evaluate diagnostics of the bathymetry, like maximum slope, minimum depth, the fractional area of shallow regions, etc.

# Questions
* For the MITgcm OBCS package, are tracers specified at the first or second wet point?
* From MITgcm's [online documentation][]:

Fig. 2.9a shows the tracer cell (synonymous with the continuity cell). The length of the southern edge, \Delta x_g, western edge, \Delta y_g and surface area, A_c, **presented in the vertical** are stored in arrays DXg, DYg and rAc. The 'g' suffix indicates that the lengths are along the defining grid boundaries. The 'c' suffix associates the quantity with the cell centers. The quantities are staggered in space and the indexing is such that DXg(i,j) is positioned to the south of rAc(i,j) and DYg(i,j) positioned to the west.

What does **presented in the vertical** mean?

[online documentation]: http://mitgcm.org/sealion/online_documents/node47.html