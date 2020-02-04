Welcome to the FESPP wiki!

FESPP, a Paraview plugin, allows you to visualize RESQML2.0 data (aka EPC files) into Paraview.

Particularly, FESPP allows you to visualize:
* 2d grids (horizon) and their properties on nodes
* IJK grids (reservoir) and their properties, potentially time ones, on cells
  * LGR are imported as normal IJK grids.
  * Subrepresentations allow to import properties on only a part of the IJK grid. 
* unstructured grid (reservoir) and their properties on cells
* polyline sets (fault)
* wellbore trajectories. No marker, no well log yet.
* triangulated surfaces (horizon and fault)

Partial properties can also be imported (for example properties in an EPC which reference an IJK grid of another EPC).