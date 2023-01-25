# GUI Parameters
GUI information for the epc reader can be found in file Energistics.xml. In category:
```xml
<SourceProxy  name="EPCReader" 
              class="vtkEPCReader" 
              label="Energistics Packaging Conventions (EPC) Reader">
  ...
</SourceProxy>
```

## _file management_

![sequence diagram](images/file_management.png)

### _1. add file_

This property specifies the filename to add for the epc reader.

**hint:** specify file type to open in plugin (.epc only)
```xml
  <StringVectorProperty clean_command="ClearFileName" 
                        command="AddFileNameToFiles" 
                        name="FileName" 
                        number_of_elements="1" 
                        repeat_command="1" 
                        label="add file">

    <FileListDomain name="files" />
    <Documentation>This property specifies the file name for the epc reader.</Documentation>
    <Hints>
      <FileChooser extensions="epc" file_description="epc file to load" />
    </Hints>
  </StringVectorProperty>
```

### _2. file list_

list of all files loaded in the reader

```xml
  <StringVectorProperty command="GetAllFiles" 
                        information_only="1" 
                        name="FilesInfo">

    <StringArrayHelper />
  </StringVectorProperty>

  <StringVectorProperty name="Files" 
                        command="SetFiles" 
                        number_of_elements="1" 
                        repeat_command="1" 
                        label="all files loaded">

    <ArraySelectionDomain name="FilesList">

      <RequiredProperties>

        <Property function="FilesInfo" 
                  name="FilesInfo" />
      </RequiredProperties>
    </ArraySelectionDomain>
  </StringVectorProperty>
```

## _TreeView_

![sequence diagram](images/treeview.png)

### _1. assembly tag_
  
This is simply an int that changes whenever a new epc file is built by the reader. 
This can be used to determine if the treeview should be displayed whenever the reader is updated.
```xml
  <IntVectorProperty name="AssemblyTag" command="GetAssemblyTag" information_only="1">
  </IntVectorProperty>
```
### 2. _data assembly_

AssemblyTag == 0 implies there's no data supported in the file, in which case, we want to hide this widget entirely

l'arborescence est defini par le DataAssemblyDomain

```xml
  <StringVectorProperty name="Selectors" 
                        command="AddSelector" 
                        clean_command="ClearSelectors" 
                        repeat_command="1" 
                        number_of_elements_per_command="1" 
                        panel_widget="data_assembly_editor">

      <DataAssemblyDomain name="data_assembly">
          <RequiredProperties>
              <Property function="Tag" name="AssemblyTag" />
          </RequiredProperties>
      </DataAssemblyDomain>

      <Hints>
          <PropertyWidgetDecorator  type="GenericDecorator" 
                                    mode="visibility" 
                                    property="AssemblyTag" 
                                    value="0" 
                                    inverse="1" />
					  
          <Expansion depth="1" />
      </Hints>
  </StringVectorProperty>
```

## _wellbore marker parameter_

![sequence diagram](images/wellbore_marker_properties.png)

options for wellbore marker

### _1. enable/disable marker orientation_

```xml
  <IntVectorProperty  name="MarkerOrientation" 
                      command="setMarkerOrientation" 
                      number_of_elements="1" 
                      default_values="1">

    <BooleanDomain name="bool" />
  </IntVectorProperty>
```

### _2. marker size_

```xml
  <IntVectorProperty  name="MarkerSize" 
                      command="setMarkerSize" 
                      number_of_elements="1" 
                      default_values="10">
  </IntVectorProperty>
```

### _3. group properties_

```xml
  <PropertyGroup label="Wellbore marker">
    <Property name="MarkerOrientation" />
    <Property name="MarkerSize" />
  </PropertyGroup>
```