# Mapper

## data repository TO vtkPartitionedDataSetCollection
this mapper serves as an interface between the reader (epcReader) and the source (etpSource) and the loading of the different resqml representation.

<a href="https://vtk.org/doc/nightly/html/classvtkPartitionedDataSetCollection.html" target="_blank">vtkPartitionedDataSetCollection</a> is composed of a set of <a href="https://vtk.org/doc/nightly/html/classvtkPartitionedDataSet.html" target="_blank">vtkPartionedDataSet</a> (hierarchy/view) and a <a href="https://vtk.org/doc/nightly/html/classvtkDataAssembly.html" target="_blank">vtkDataAssembly</a> (assembly/treeview).

 :warning: For a vtkDataAssembly is associated with a vtkPartitionedDataSetCollection, each of the dataset-indices is simply the index of a partitioned-dataset in the vtkPartitionedDataSetCollection

when the reader or source provides input to the repository
* Create data repository for epc file or etp store.
  
> API add file to repository (EPCReader)
```c++
  std::string addFile(const char *file);
```

> API custom etp connection (ETPSource)
```c++
  std::vector<std::string> connect(const std::string etp_url, const std::string data_partition, const std::string auth_connection);
  std::string addDataspace(const char *dataspace);
  void disconnect();
```

* the treeview (<a href="https://vtk.org/doc/nightly/html/classvtkDataAssembly.html" target="_blank">vtkDataAssembly</a>) is created from the repository with the _buildDataAssemblyFromDataObjectRepo_ method

In the XML hierarchy of the vtkDataAssembly, attributes have been added, which you will find below.
| **Attribute** | **Applied to**          | **Description**                                                                                                                                                                                                                     |
|--------------|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|              | On each block            | Identifier of the block corresponding to "_"+ UUID of the Resqml object.                                                                                                                                                           |
| id           | On each block            | Unique ID of the node in the treeview.                                                                                                                                                                                             |
| label        | On each block            | The label displayed in the treeview.                                                                                                                                                                                               |
| type         | On each block            | Represents the data type using the following values: Unknown 0, Collection 1, Representation 2, SubRepresentation 3, Properties 4, Wellbore 5, WellboreTrajectory 6, WellboreFrame 7, WellboreChannel 8, WellboreMarkerFrame 9, WellboreMarker 10, WellboreCompletion 11, TimeSeries 12, Perforation 13, Partial 14. |
| connection   | Block perforation type | Corresponds to the Resqml connectionId.                                                                                                                                                                                             |
| skin         | Block perforation type | Corresponds to the skin value of the perforation.                                                                                                                                                                                  |
| diameter     | Block perforation type | Corresponds to the diameter value of the perforation.                                                                                                                                                                              
| metadata     | On each block | metadata. 
|

> API get the assembly
```c++
  vtkDataAssembly *GetAssembly();
```

* set treeview selection
```c++
  std::string selectNodeId(int node);
  void clearSelection();
```

* set wellbore options
 
```c++
	void setMarkerOrientation(bool orientation);
	void setMarkerSize(int size);
```

* get/load representation
```c++
	vtkPartitionedDataSetCollection *getVtkPartitionedDatasSetCollection(const double time, const int nbProcess = 1, const int processId = 0);
```


## mapper list

| Classname | Resqml | Vtk | additional information |
| ------ | ------ | ------ | ------ |
| ResqmlGrid2dToVtkStructuredGrid | [Grid2dRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_grid2d_representation.html) | [vtkStructuredGrid](https://vtk.org/doc/nightly/html/classvtkStructuredGrid.html) |  |
| ResqmlIjkGridSubRepToVtkUnstructuredGrid | [SubRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_sub_representation.html) | [vtkUnstructuredGrid](https://vtk.org/doc/nightly/html/classvtkUnstructuredGrid.html) | supporting grid = resqml AbstractIjkGridRepresentation |
| ResqmlIjkGridToVtkUnstructuredGrid | [AbstractIjkGridRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2_1_1_abstract_ijk_grid_representation.html) | [vtkUnstructuredGrid](https://vtk.org/doc/nightly/html/classvtkUnstructuredGrid.html) |  |
| ResqmlPointSetToVtkPolyVertex| [PointSetRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2_1_1_point_set_representation.html) | [vtkPolyVertex](https://vtk.org/doc/nightly/html/classvtkPolyVertex.html) |  |
| ResqmlPolylineSetToVtkPolyData| [PolylineSetRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_polyline_set_representation.html) | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) |  |
| ResqmlPolylineToVtkPolyData | [PolylineRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_polyline_representation.html) | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) |  |
| ResqmlPropertyToVtkDataArray | [AbstractValuesProperty](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2_1_1_abstract_values_property.html) | [vtkDataArray](https://vtk.org/doc/nightly/html/classvtkDataArray.html) | properties representation |
| ResqmlTriangulatedToVtkPolyData | [TriangulatedSetRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_triangulated_set_representation.html) | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) | only 1 patch |
| ResqmlTriangulatedSetToVtkPartitionedDataSet | [TriangulatedSetRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_triangulated_set_representation.html) | [vtkPartitionedDataSet](https://vtk.org/doc/nightly/html/classvtkPartitionedDataSet.html) | multi patch |
| ResqmlUnstructuredGridSubRepToVtkUnstructuredGrid | [SubRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_sub_representation.html) | [vtkUnstructuredGrid](https://vtk.org/doc/nightly/html/classvtkUnstructuredGrid.html) | supporting grid = resqml UnstructuredGridRepresentation |
| ResqmlUnstructuredGridToVtkUnstructuredGrid | [UnstructuredGridRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_unstructured_grid_representation.html) |[vtkUnstructuredGrid](https://vtk.org/doc/nightly/html/classvtkUnstructuredGrid.html) |  |
| ResqmlWellboreChannelToVtkPolyData | [AbstractValuesProperty](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2_1_1_abstract_values_property.html) | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) | WellboreFrameRepresentation property |
| ResqmlWellboreFrameToVtkPartitionedDataSet | [WellboreFrameRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_wellbore_frame_representation.html) | [VtkPartitionedDataSet](https://vtk.org/doc/nightly/html/classvtkPartitionedDataSet.html) |  |
| ResqmlWellboreMarkerFrameToVtkPartitionedDataSet | [WellboreMarkerFrameRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_wellbore_marker_frame_representation.html) | [VtkPartitionedDataSet](https://vtk.org/doc/nightly/html/classvtkPartitionedDataSet.html) |  |
| ResqmlWellboreMarkerToVtkPolyData | [WellboreMarker](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_wellbore_marker.html) | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) / [vtkSphereSource](https://vtk.org/doc/nightly/html/classvtkSphereSource.html) |  |
| ResqmlWellboreTrajectoryToVtkPolyData | [WellboreTrajectoryRepresentation](https://f2i-consulting.com/fesapi/doxygen/2.14/classresqml2__0__1_1_1_wellbore_trajectory_representation.html) | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) |  |
| WitsmlWellboreCompletionPerforationToVtkPolyData |  | [vtkPolyData](https://vtk.org/doc/nightly/html/classvtkPolyData.html) | WITSML2_1_NS::WellboreCompletion::WellReservoirConnectionType::PERFORATION |
| WitsmlWellboreCompletionToVtkPartitionedDataSet | [WellboreCompletion ](https://f2i-consulting.com/fesapi/doxygen/2.14/classwitsml2__1_1_1_wellbore_completion.html) | [VtkPartitionedDataSet](https://vtk.org/doc/nightly/html/classvtkPartitionedDataSet.html) | actually a set of perforations  |

