It's a set of epc file.

action | call 
------ | ---- 
load uuid to the renderView | visualize(uuid) 
unload uuid | unvisualize(uuid)
Add file to tree representation | addEpcDocument(fileName)
get the representation to disply in renderView | getVisualization() 
get information for calculate TreeView representation | getAllVtkEpcCommons() 
get list of epc file | getAllVtkEpcDocuments()
get epc file which contain uuid | getVtkEpcDocument(uuid)
get the datatype of a particular dataobject for 1 uuid | getTypeInEpcDocument(uuid)