# Binary installation on Windows
* Download latest version in https://github.com/F2I-Consulting/fespp/releases
  * Go in "Assets" section (which you can expand) and pick the right zip file for your particular ParaView version
* Uncompress the zip in the "...\PARAVIEW_INSTALL\bin\paraview-5.*\plugins" directory of your ParaView install.
  * The Fespp folder should now be present in "bin\paraview-5.*\plugins" next to the other plugins.
* Run Paraview
* Click on Tools menu, then "Manage plugins..."
![sequence diagram](images/managePlugins.png)
* Click on "Load New ..." button and select Fespp.dll which is located in the "bin\paraview-5.*\plugins" directory of ParaView install. Is is also advised to check the box "Auto Load" in order not to have to manually load the plugin at each ParaView startup.
![sequence diagram](images/pluginManager.png)
* Click on "Close" button 

# Import a an EPC file
* Just click on the menu "File" > "Open..." or directly click on "Open" icon of toolbar

![sequence diagram](images/epcOpenFile.png)
* A file dialog opens where you can select the EPC file
* Click on OK button. The file should now load into the "Properties" panel where you can check which dataobjects you want to visualize.
![sequence diagram](images/treeview.png)

# Create a ETP source (only if FESPP has been build with ETP support)
* Just click on the menu "Sources" > "Alphabetical" > "ETP1.2 Store".

![sequence diagram](images/createETPsource.png)
* A New Pipeline has been added.
  
![sequence diagram](images/newPipeline.png)
* in the properties of the pipeline, set the connection data to the ETP server and click on "Connect" button.

![sequence diagram](images/etp_connection.png)
* choose your dataspace.

![sequence diagram](images/dataspaces.png)
* Treeview appears after it is loaded 

![sequence diagram](images/treeview.png)