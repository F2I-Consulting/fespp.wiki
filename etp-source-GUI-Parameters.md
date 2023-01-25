# GUI Parameters
GUI information for the etp sourcer can be found in file Energistics.xml. In category:
```xml
<SourceProxy  name="ETPsource" 
              class="vtkETPSource" 
              label="ETP1.2 Store">
  ...
</SourceProxy>
```

## _etp connect/disconnect_

this property specifies the connection/disconnection parameters to a server etp.

### _1. tag_

connection options (visibility/activation) are managed by tags

#### connection tag
```xml
        <IntVectorProperty  name="ConnectionTag" 
                            command="GetConnectionTag" 
                            information_only="1">
        </IntVectorProperty>
```

#### disconnection tag

```xml
        <IntVectorProperty  name="DisconnectionTag"
                            command="GetDisconnectionTag"
                            information_only="1">
        </IntVectorProperty>
```

### _2. options_

#### <u>ETP Url</u>
This property specifies the string used to describe the ETP Url

**default value:** "_wss://osdu-ship.msft-osdu-test.org:443/oetp/reservoir-ddms/_" 

**hint:** specify the state of this field. To activate it with ConnectionTag = 1.

```xml
  <StringVectorProperty command="setETPUrlConnection"
                        default_values="wss://osdu-ship.msft-osdu-test.org:443/oetp/reservoir-ddms/" 
                        name="ETPUrl" 
                        label="ETP Url" 
                        number_of_elements="1" 
                        panel_visibility="default">

    <Hints>
					
      <PropertyWidgetDecorator  type="GenericDecorator" 
                                mode="enabled_state" 
                                property="ConnectionTag" 
                                value="0" 
                                inverse="1" />
		</Hints>
  </StringVectorProperty>
```

#### <u>Data Partition</u>
This property specifies the string used to choose the "data partition".

**default value:** "_opendes_" 

**hint:** specify the state of this field. To activate it with ConnectionTag = 1.

```xml
  <StringVectorProperty name="DataPartition" 
                        command="setDataPartition"
                        number_of_elements="1" 
                        default_values="opendes">

    <Hints>
					
      <PropertyWidgetDecorator  type="GenericDecorator" 
                                mode="enabled_state" 
                                property="ConnectionTag" 
                                value="0" 
                                inverse="1" />
    </Hints>
  </StringVectorProperty>
```

#### <u>Authentification</u>
This property indicates which "authentification" type mode will be used.

**values list:** 
* Bearer
* Basic

**default value:** "_Bearer_" 

**hint:** specify the state of this field. To activate it with ConnectionTag = 1.

```xml
  <IntVectorProperty  name="Authentification" 
                      command="setAuthType" 
                      number_of_elements="1" 
                      default_values="0">

    <EnumerationDomain name="enum">

      <Entry value="0" text="Bearer"/>
      <Entry value="1" text="Basic"/>
    </EnumerationDomain>

    <Hints>

      <PropertyWidgetDecorator  type="GenericDecorator" 
                                mode="enabled_state" 
                                property="ConnectionTag" 
                                value="0" 
                                inverse="1" />
    </Hints>
  </IntVectorProperty>
```

#### <u>Authorization password</u>
This property specifies the string used to describe the password authorization.

**hint:** specify the state of this field. To activate it with ConnectionTag = 1.

```xml
  <StringVectorProperty command="setAuthPwd" 
                        default_values="" 
                        name="AuthPwd" 
                        number_of_elements="1" 
                        panel_visibility="default">

    <Hints>

      <PropertyWidgetDecorator  type="GenericDecorator" 
                                mode="enabled_state" 
                                property="ConnectionTag" 
                                value="0" 
                                inverse="1" />
    </Hints>
  </StringVectorProperty>
```

#### <u>connect button</u>
![sequence diagram](images/etp_connection.png)

**hint:** specify the state of this field. To activate it with ConnectionTag = 1.

```xml
  <Property name="Connect" 
            command="confirmConnectionClicked">
				
    <Hints>

      <PropertyWidgetDecorator  type="GenericDecorator" 
                                mode="visibility" 
                                property="ConnectionTag" 
                                value="0" 
                                inverse="1" />
    </Hints>
  </Property>
```

#### <u>disconnect button</u>
![sequence diagram](images/etp_disconnection.png)

**hint:** specify the state of this field. To activate it with DisconnectionTag = 1.

```xml
  <Property name="Disconnect"
            command="disconnectionClicked">
				
    <Hints>
					
      <PropertyWidgetDecorator  type="GenericDecorator"
                                mode="visibility"
                                property="DisconnectionTag"
                                value="0"
                                inverse="1" />
    </Hints>
  </Property>
```

#### <u>group</u>
this options are grouped in "ETP connection".

```xml
  <PropertyGroup label="ETP Connection">

    <Property name="ETPUrl" />
    <Property name="DataPartition" />
    <Property name="Authentification" />
    <Property name="AuthPwd" />
    <Property name="Connect" />
    <Property name="Disconnect" />
  </PropertyGroup>
```
## _DataSpaces_

![sequence diagram](images/dataspaces.png)

List server dataspaces.

```xml
  <StringVectorProperty command="GetAllDataspaces" 
                        information_only="1" 
                        name="DataspacesInfo">

    <StringArrayHelper />
  </StringVectorProperty>

  <StringVectorProperty name="Dataspaces" 
                        command="SetDataspaces" 
                        number_of_elements="1" 
                        animateable="0">

    <StringListDomain name="array_list">

      <RequiredProperties>

          <Property name="DataspacesInfo"
                    function="ArrayList" />
      </RequiredProperties>
    </StringListDomain >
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