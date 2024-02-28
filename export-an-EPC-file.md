The ParaView (VTK) object types that can be exported are:
 * vtkUnstructuredGrid
 * vtkPartitionedDataSetCollection (only partitions of type vtkUnstructuredGrid)
 * The data arrays for the two object types mentioned above.
These ParaView (VTK) objects will be exported to an epc file under the RESQML UnstructuredGrid type / RESQML Property type

## Usage:
* Just click on the menu "File" > "Save Data..." or directly on the "Save Data" icon of toolbar
![sequence diagram](images/epcSaveData.png)
OR
![sequence diagram](images/epcSaveDataIcon.png)

* A file dialog open where you can select the resulting EPC file.
* Click on OK button. The file should now be saved

## Important:
The exporter save only vtkUnstructuredGrid loaded