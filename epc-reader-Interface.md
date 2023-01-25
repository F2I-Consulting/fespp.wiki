# Interface

* [inheritance]
* [multi process]
* [file management]
* [treeview]
* [wellbore properties]

[inheritance]: <#inheritance>
[multi process]: <#multi-process>
[file management]: <#file-management>
[treeview]: <#treeview>
[wellbore properties]: <#Wellbore-properties>

---  
 
## inheritance
[&uarr; Back to top](#top)

This class "vtkEPCReader" inherits from "<a href="https://vtk.org/doc/nightly/html/classvtkPartitionedDataSetCollectionAlgorithm.html" target="_blank">vtkPartitionedDataSetCollectionAlgorithm</a>"

redefinition of the "RequestData" method for the needs of the reader
* verify: the elements selected in the tree structure are indeed loaded
* get the index of the "time_steps" for set the mapper (_<a href="https://github.com/F2I-Consulting/fespp/wiki/mapper#ResqmlDataRepositoryToVtkPartitionedDataSetCollection" target="_blank">ResqmlDataRepositoryToVtkPartitionedDataSetCollection</a> repository_)
* loads the objects selected for the representation of the "<a href="https://vtk.org/doc/nightly/html/classvtkPartitionedDataSetCollection.html" target="_blank">vtkPartitionedDataSetCollection</a>"
  
## Multi process 
[&uarr; Back to top](#top)

Get/set the multi process controller to use for coordinated reads.
By default, set to the global controller.

_declaration_
 ```c++
	vtkGetObjectMacro(Controller, vtkMultiProcessController);
	void SetController(vtkMultiProcessController *controller);
 ```

_variable_
```c++
  vtkMultiProcessController *Controller;
```

_call_
```c++
  vtkCxxSetObjectMacro(vtkEPCReader, Controller, vtkMultiProcessController);
```

## File management
[&uarr; Back to top](#top)

### _1. create reader pipeline_
The source used to build the pipeline is a file
see the <a href="https://github.com/F2I-Consulting/fespp/wiki/epc-reader-GUI-Parameters" target="_blank">GUI parameters</a> file "proxy source"

### _2. added file(s)_

```c++
  const char *GetFileName(int index) const;
	void AddFileNameToFiles(const char *fname);
	void ClearFileName();
	size_t GetNumberOfFileNames() const;
  void SetFiles(const std::string& file);
  vtkStringArray* GetAllFiles();
```

_variable_
```c++
  vtkSmartPointer<vtkStringArray> Files;
  std::set<std::string> FilesList;
  std::set<std::string> FileNamesLoaded;
```

  ## Treeview
[&uarr; Back to top](#top)

Assemblies (<a href="https://vtk.org/doc/nightly/html/classvtkDataAssembly.html" target="_blank">vtkDataAssembly</a>) provide yet another way to select blocks/assemblies to load, if available in the dataset. If a block (or assembly) is enabled in block (or assembly) selection or using the assembly selector, it is treated as enabled and will be loaded.

This method returns the vtkDataAssembly. Since toto can have multiple fichiers, all are nested 
under the root "data" node. If the file has no assemblies, this will return nullptr.

_declaration_
```c++
  vtkDataAssembly* GetAssembly();
```

Whenever the assembly is changed, this tag gets changed. Note, users should not assume that this is monotonically increasing but instead simply rely on its value to determine if the assembly may have changed since last time.

It is set to 0 whenever there's no valid assembly available.

_declaration_
```c++
  vtkGetMacro(AssemblyTag, int);
```
_variable_
```c++
  int AssemblyTag;
```

API to specify selectors that indicate which branches on the assembly are chosen.

_declaration_
```c++
	bool AddSelector(const char *selector);
	void ClearSelectors();
	void SetSelector(const char* selector);
```

API to access selectors.

_declaration_
```c++
	int GetNumberOfSelectors() const;
	const char *GetSelector(int index) const;
```

_variable_
```c++
	std::set<std::string> selectors;
```

## Wellbore properties 
[&uarr; Back to top](#top)

Wellbore marker properties.

_declaration_
```c++
	void setMarkerOrientation(bool orientation);
	void setMarkerSize(int size);
```
_variable_
```c++
	bool MarkerOrientation;
	int MarkerSize;
```