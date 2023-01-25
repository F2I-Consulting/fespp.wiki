# Interface

- [Interface](#interface)
  - [inheritance](#inheritance)
  - [Multi process](#multi-process)
  - [connection management](#connection-management)
  - [Treeview](#treeview)
  - [Wellbore properties](#wellbore-properties)

[inheritance]: <#inheritance>
[multi process]: <#multi-process>
[connection management]: <#connection-management>
[treeview]: <#treeview>
[wellbore properties]: <#Wellbore-properties>

---  
 
## inheritance
[&uarr; Back to top](#top)

This class "vtkETPSouorce" inherits from "<a href="https://vtk.org/doc/nightly/html/classvtkPartitionedDataSetCollectionAlgorithm.html" target="_blank">vtkPartitionedDataSetCollectionAlgorithm</a>"

redefinition of the "RequestData" method for the needs of the reader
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

## connection management
[&uarr; Back to top](#top)

API Set the url for ETP connection.
```c++
	void setETPUrlConnection(char *etp_url);
```
_variable_
```c++
std::string ETPUrl;
```

API Set the data partition for ETP connection.
```c++
	void setDataPartition(char *data_partition);
```
_variable_
```c++
	std::string DataPartition;
```

API Set the Auth for ETP connection.
```c++
	void setAuthType(int auth_type);
	void setAuthPwd(char *auth_connection);
```
_variable_
```c++
	std::string Authentification;
	std::string AuthPwd;
```

API when Click on button (connect/disconnect)
```c++
	void confirmConnectionClicked();
	void disconnectionClicked();
```

once connected.
the etp server returns the list of dataspaces.
API Get/Set the dataspaces received.
```c++
	void SetDataspaces(const char *dataspace);
	vtkGetObjectMacro(AllDataspaces, vtkStringArray);
```
_variable_
```c++
	vtkStringArray *AllDataspaces;
```

  ## Treeview
[&uarr; Back to top](#top)

Assemblies (<a href="https://vtk.org/doc/nightly/html/classvtkDataAssembly.html" target="_blank">vtkDataAssembly</a>) provide yet another way to select blocks/assemblies to load, if available in the dataset. If a block (or assembly) is enabled in block (or assembly) selection or using the assembly selector, it is treated as enabled and will be loaded.

This method returns the vtkDataAssembly. Since toto can have multiple fichiers, all are nested 
under the root "data" node. If the ETP server has no assemblies, this will return nullptr.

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