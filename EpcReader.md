It's composed of 3 files:
* EpcReader.xml
* EpcReader.h
* EpcReader.cxx

# xml

List of reader parameters:
Parameter name | Type | Description | visibility
-------------- | ---- | ----------- | ----------
EPCReader | SourceProxy | proxy attached to pipeline | internal
FilesList | ArraySelectionDomain  | list of files added | never
UuidList | ArraySelectionDomain  | list of uuid loaded | never
MarkerOrientation | IntVectorProperty  | boolean for visualize marker orientation or not | default
MarkerSize | IntVectorProperty  | marker size | default

The "visibility" is the presence or not in the property panel

# c++

The EpcReader is a vtkMultiBlockDataSetAlgorithm and is linked to a VtkEpcDocumentSet

action | call | result
------ | ---- | ------
Add file to pipe | SetFilesList(fileName,status) | add a epc file to VtkEpcDocumentSet
check uuid to pipe | SetUuidList(fileName,status) | visualize(load) or unvisualize(unload) a uuid of VtkEpcDocumentSet
change marker size | setMarkerSize(size) | modify size for all markers
change marker orientation | setMarkerOrientation(bool) | activate orientation or not for all markers
