* [user interaction]
* [automatic interaction]

[user interaction]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#user-interaction>
[automatic interaction]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#automatic-interaction>
# user interaction

## check uncheck uuid

![sequence diagram](images/status_uuid_sequence_diagram.png)

UuidList.SetStatus(uuid, status) -> adds or changes the status of uuid from the EpcDocument pipe property UuidList.
```
if (status == 0) {
	unvisualize(uuid);
} else {
	visualize(uuid);
}
```

##  automatic interaction

* [add file]
* [check uuid]

[add file]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#add-file>
[check uuid]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#check-uuid>

### add file

![sequence diagram](images/status_file_sequence_diagram.png)

FilesList.SetStatus(fileName, status) -> adds or changes the status of file from the EpcDocument pipe property FileList
multi-status isn't yet implemented

### check uuid

As for the manual check [check uncheck uuid]

[check uncheck uuid]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#check-uncheck-uuid>