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
The PQSelectionPanel intercepts the stateSaved signal and performs the following tasks:

![algorithm diagram](images/save_state_algorithm_diagram.png)

### Result
the pvsm file looks like this:
```html
<ParaView>
  <ServerManagerState version="5.8.0">
	...
	<ProxyCollection name="sources">
	  ...
      <Item id="xxx" name="To delete (Artefact create by File-Open EPC)" logname="xxxxxx"/>
	  ...
    </ProxyCollection>
	...
  </ServerManagerState>
  ...
</ParaView>
<EpcDocument>
   ... 
</EpcDocument>
```

with:
* in tag files, list files loaded in panel selection
* in tag uuids, list uuid checked in panel selection


# Load state