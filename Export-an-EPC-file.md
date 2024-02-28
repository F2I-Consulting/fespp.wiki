The ParaView (VTK) object types that can be exported are:
 * vtkUnstructuredGrid
 * vtkPartitionedDataSetCollection (only partitions of type vtkUnstructuredGrid)
 * The data arrays for the two object types mentioned above.

These ParaView (VTK) objects will be exported to an epc file as RESQML Unstructured Grid Representation and RESQML Continuous or Discrete Properties

## Usage:
* Just click on the menu "File" > "Save Data..." or directly on the "Save Data" icon of toolbar
![sequence diagram](images/epcSaveData.png)
OR
![sequence diagram](images/epcSaveDataIcon.png)

* A file dialog opens where you can select the resulting EPC file.
* Click on OK button. The file should now be saved.

## Important:
A RESQML unstructured grid representation first needs to be checked in its tree before to be exported.