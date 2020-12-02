# common method
action | call 
------ | ---- 
load uuid to the renderView | visualize(uuid) 
unload uuid | remove(uuid)
get the representation to display in renderView | getOutput() 

# object type link 
fesapi object | class | Vtk object | details
------------- | ----- | ---------- | -------
fesapi/resqml2/Grid2dRepresentation | VtkGrid2DRepresentation | vtkPolyData | no detail
fesapi/resqml2/AbstractIjkGridRepresentation | VtkIjkGridRepresentation | vtkUnstructuredGrid  | [VtkIjkGridRepresentation]
fesapi/resqml2/PolylineSetRepresentation | VtkPolylineRepresentation | vtkPolyData | no detail 
fesapi/resqml2/TriangulatedSetRepresentation | VtkTriangulatedRepresentation | vtkPolyData | no detail  
fesapi/resqml2/UnstructuredGridRepresentation | VtkUnstructuredGridRepresentation | vtkUnstructuredGrid | [VtkUnstructuredGridRepresentation]
fesapi/resqml2/WellboreFrameRepresentation | VtkWellboreFrame | vtkMultiBlockDataSet | no detail
fesapi/resqml2/WellboreMarker | VtkWellboreMarker | vtkPolyData | no detail 
fesapi/resqml2/WellboreTrajectoryRepresentation | VtkWellboreTrajectoryRepresentation | vtkPolyData | no detail 

# Properties
## ContinuousProperty

for fesapi object |  class | Vtk object | details
----------------- | ------ | ---------- | --------
Grid2dRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
AbstractIjkGridRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
PolylineSetRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
TriangulatedSetRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
UnstructuredGridRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
Wellbore | VtkWellboreChannel | vtkPolyData* | [VtkWellboreChannel]

## DiscreteProperty

for fesapi object | class | Vtk object | details
----------------- | ------ | ---------- | --------
Grid2dRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
AbstractIjkGridRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
PolylineSetRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
TriangulatedSetRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
UnstructuredGridRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
Wellbore | VtkWellboreChannel | vtkPolyData* | [VtkWellboreChannel]

## CategoricalProperty

for fesapi object | class | Vtk object | details
----------------- | ------ | ---------- | --------
Grid2dRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
AbstractIjkGridRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
PolylineSetRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
TriangulatedSetRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
UnstructuredGridRepresentation | VtkProperty | vtkDataArray | [VtkProperty]
Wellbore | VtkWellboreChannel | vtkPolyData* | [VtkWellboreChannel]

[VtkIjkGridRepresentation]: <https://github.com/F2I-Consulting/fespp/wiki/resqml-Representation#VtkIjkGridRepresentation>
[VtkUnstructuredGridRepresentation]: <https://github.com/F2I-Consulting/fespp/wiki/resqml-Representation#VtkUnstructuredGridRepresentation>
[VtkProperty]: <https://github.com/F2I-Consulting/fespp/wiki/resqml-Representation#VtkProperty>
[VtkWellboreChannel]: <https://github.com/F2I-Consulting/fespp/wiki/resqml-Representation#VtkWellboreChannel>

---

# details

## VtkIjkGridRepresentation

supports:
multiprocessor for file with hyperslabing capacity and genometry not compressed

## VtkUnstructuredGridRepresentation

optimizations
face count per cell | vtk object
------------------- | ----------
4 | VTK_TETRA
5 | VTK_WEDGE if (faces with 4 nodes == 3)
5 | VTK_PYRAMID if (faces with 4 nodes == 1)
6 | VTK_HEXAHEDRON
7 | VTK_PENTAGONAL_PRISM
8 | VTK_HEXAGONAL_PRISM

## VtkProperty

supports:
```
gsoap_eml2_3::resqml22__IndexableElement__nodes
gsoap_eml2_3::resqml22__IndexableElement__cells
gsoap_eml2_3::resqml22__IndexableElement__triangles
```
## VtkWellboreChannel

Representation by vtkTubeFilter


