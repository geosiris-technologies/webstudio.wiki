Description of Webstudio menus

# File
![File menu](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/interface_main_menu_file.png)

## Menu elements : 

### Load EPC/XML : 

This option is used to import epc/xml data in the Webstudio workspace. If you load an other type of file or a non readable energyml file, it will be stored in the workspace as an additional file (see. element [Show workspace tree](#show-workspace-tree)).

**Note :** Using this option will entirely replace the workspace, and erase every previously loaded/created data.

### Import EPC/XML :

Same as [load menu](#load-epcxml-), but doesn't erase data from the workspace.

### Export workspace to EPC file (all elements) : 

Export the entire workspace, enegyml objects and additional files (see. [Show workspace tree](#show-workspace-tree)) to an EPC file.

### Export workspace to EPC file (partial) : 

Export element of the workspace. The user is invited to choose the energyml object he wants to export in an EPC file.

### Show workspace tree :

The workspace tree view shows every energyml objects (only their title and *Uuid*). 

It also shows other files imported by the user such as *pdf* files or any other file the user wants to package in the future exported EPC file.
These additional files can be visualised/download with a *left click* on their name, or removed from the workspace with the *trash button*.

# Edit

# Show/Hide console

# EPC graph