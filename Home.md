Welcome to the nestedModelMaker wiki! We're mostly using this as a todo list right now.

# Questions
* For the MITgcm OBCS package, are tracers specified at the first or second wet point?
* From MITgcm's [online documentation][]:

Fig. 2.9a shows the tracer cell (synonymous with the continuity cell). The length of the southern edge, \Delta x_g, western edge, \Delta y_g and surface area, A_c, **presented in the vertical** are stored in arrays DXg, DYg and rAc. The 'g' suffix indicates that the lengths are along the defining grid boundaries. The 'c' suffix associates the quantity with the cell centers. The quantities are staggered in space and the indexing is such that DXg(i,j) is positioned to the south of rAc(i,j) and DYg(i,j) positioned to the west.

What does **presented in the vertical** mean?

[online documentation]: http://mitgcm.org/sealion/online_documents/node47.html