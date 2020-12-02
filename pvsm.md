* [Save state]
* [Load state]

[Save state]: <https://github.com/F2I-Consulting/fespp/wiki/pvsm#save-state>
[Load state]: <https://github.com/F2I-Consulting/fespp/wiki/pvsm#load-state>

# Save state

## Sequence diagram

![sequence diagram](images/save_state_sequence_diagram.png)

### Default ParaView
By default ParaView created a pvsm xml file with the following tags:
```html
<ParaView>
  <ServerManagerState version="5.8.0">
	...
	<ProxyCollection name="sources">
	  ...
      <Item id="xxx" name="EpcDocument" logname="xxxxxx"/>
	  ...
    </ProxyCollection>
	...
  </ServerManagerState>
  ...
</ParaView>
```
The ProxyCollection name="sources" name is the pipeline name.

### With Fespp
The PQControler intercepts the stateSaved signal and performs the following tasks:

![algorithm diagram](images/save_state_algorithm_diagram.png)

#### What for ?
- change name: Don't have 2 EpcDocument pipeline after a load and save date.
- new tag: indicates whether an EpcDocument belongs to the pvsm AND Provides the files loaded and the uuid checked on treeView.

### Result
the pvsm file looks like this:
```html
<ParaView>
  <ServerManagerState version="5.8.0">
	...
	<ProxyCollection name="sources">
	  ...
      <Item id="xxx" name="EpcDocument-dd.MM.yyyy-hh:mm:ss" logname="xxxxxx"/>
	  ...
    </ProxyCollection>
	...
  </ServerManagerState>
  ...
  <EpcDocument>
    <files>
      <name value="xxxxx.epc"/>
      ...
    </files>
    <uuids>
      <uuid value="xxxxxxxx"/>
      ...
    </uuids>
  </EpcDocument> 
</ParaView>
```

with:
* in tag files, list files loaded in panel selection
* in tag uuids, list uuid checked in panel selection


# Load state

## Sequence diagram

![sequence diagram](images/load_state_sequence_diagram.png)

### Default ParaView
By default ParaView loads a pvsm xml file from the tag
```html
<ParaView>
	...
	...
</ParaView>
```

### With Fespp
The PQControler intercepts the stateLoaded signal and performs the following tasks:

![algorithm diagram](images/save_state_algorithm_diagram.png)

### Result
2 pipelines
#### load state pipeline
pipe name: EpcDocument-dd.MM.yyyy-hh:mm:ss
No interaction with treeView. An identical representation of the backup.

#### EpcDocument pipe
The PQSelectionPanel (TreeView) is updated with files and uuids checked.
This update automatically loads the representation in the "EpcDocument".

