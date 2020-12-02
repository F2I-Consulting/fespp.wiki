Loading a file is done in 2 ways:

* [load file]  (file > open)
* [Epc button]  (toolbar: Epc button)

[load file]: <https://github.com/F2I-Consulting/fespp/wiki/load-file###load-file>
[Epc button]: <https://github.com/F2I-Consulting/fespp/wiki/load-file#Epc-button>

# load file

## Sequence diagram

![sequence diagram](images/open_file_sequence_diagram.png)

### Default ParaView
By default ParaView created a pipe with file name.

### With Fespp
The PQControler intercepts the readerCreated signal and performs the following tasks:

![algorithm diagram](images/open_file_algorithm_diagram.png)

#### What for ?
- Add file in pipe "EpcDocument": [add file]
- rename new pipeline with an explicit name. This pipe can be removed, it is empty.


# Epc button

## Sequence diagram

![sequence diagram](images/load_state_sequence_diagram.png)

The "epc button" click opens a dialog box.
After validate the epc file, The PQControler add file in pipe "EpcDocument" ([add file]).

[add file]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#add-file>
[check uuid]: <https://github.com/F2I-Consulting/fespp/wiki/interaction-TreeView#check-uuid>
