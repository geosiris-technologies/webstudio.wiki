# Create objects

The Webstudio supports multiple version of every energyml packages.
New objects can be created by clicking on the big blue '+' button.

![main-interface](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/interface_main_data_201.png)

The creation interface ask for the package and version, and also the object type.
![create-object](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/interface_modal_create_object.png)

The package and object type can be chosen from expandable lists :
![create-object-pkg](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/interface_modal_create_object_pkg_list.png)
![create-object-obj-type](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/interface_modal_create_object_type_list.png)


Every newly created objects has prefilled *Citation* values. The default *Citation.Title* value is always **"Empty"**.
![create-object-new-obj](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_modal_created_object.png)


# Edit Object

## Open

To edit an object from the workspace, do a **left click** on the object in the workspace list panel.
This will open a **tab** in the *object view panel* (left panel). Multiple objects can be edited at the same time
![edit-obj-tab](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_main_data_201_open.png)

## Save modifications

⚠️ Any not explicitly saved modification will be lost ⚠️ 

Any modification in the *object view* must be "commited" to the Webstudio backend by clicking on the **Save** button. To save multiple edited object at with one action, click on the *File* ➡️ *Save all open element* (see. [save-all](https://github.com/geosiris-technologies/webstudio/wiki/Menus#save-all-open-elements-)).

## Object view

### Buttons

The object view is visualised in the UI as a *tab* in the *left panel* of the Webstudio interface.
This view contains few actions : 
- Validate : launch the validation, only for the current object
- Refresh : avoid not saved modification, and reload the object content from the Webstudio backend last saved version of this object
- Json : open a new browser window with a *Json* representation of the object (using [Gson package](https://github.com/google/gson)) ⚠️ not saved modifications will not be present in this representation ⚠️ 
- Xml : open a new browser window with the serialized object in *xml*. This xml is generated the same way for the EPC export (see. [export menu](https://github.com/geosiris-technologies/webstudio/wiki/Menus#export-workspace-to-epc-file-all-elements-)) ⚠️ not saved modifications will not be present in this representation ⚠️ 
- Auto-correct : launch a content-fix process that for example correct DOR information (see. [auto-correct DOR](https://github.com/geosiris-technologies/webstudio/wiki/Menus#auto-correct-dor-information-))
- Save : Save every modification done in this vue. Any modification done in the *object vue* must be saved, or lost.

### Objects attributes

Object vue contains up/down clickable arrows that close/open object tree vue. On the top, the *double arrows* allows to collapse/expand all attributes at any depth :
![edit-obj-tab-expanded](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_main_data_201_open_expanded.png)

Some attributes may have a blue ❓ symbol. A click on this button will show the documentation for this element. 
**Note :** The documentation is taken from the model XSD file.
![edit-obj-tab-expanded](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_main_data_201_open_expanded_properties_documentation.png)


A blue square ➕ button can be present on the right of an attribute. This button allows to add sub attribute to the current one.
![edit-obj-tab-add-attribute](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_modal_created_object_add_sub_object.png)

Here with a *TriangulatedSetRepresentation* object, we can for example add a *TrianglePatch*.
Inside a *TrianglePatch* we can add a geometry. In *Resqml* the geometry can be created from multiple types. In such case, the Webstudio propose every possible types for this attribute : 
![edit-obj-tab-add-attribute-multi-types](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_modal_created_object_add_sub_object_patch.png)

**DOR creation**

When a DOR is asked to be created, a specific interface is shown :

![edit-obj-prop-date](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/properties/interface_modal_dor.png)

This view will show every linkable object from the workspace. In this interface, some values has been filtered automatically, depending on the attribute in which the DOR will be created. For example, an attribute "interpretedFeature" will only show "Features" elements. this operation allows to automatically fill DOR information such as *Title*, *ContentType*/*QualifiedType*.

Of course if you want to set a value not directly accessible from the interface, it is possible with the field "External reference", that will write the *Uuid* without verification nor automatic fields filling.

### Properties

Some attributes in the object tree may be shown with a **bold font**. A **left click** on a bold element will open an interface (at the bottom of the *object view*) to edit the properties of this attribute.
![edit-obj-tab-expanded-properties](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/element-tab/interface_main_data_201_open_expanded_properties.png)

The interface contains special actions for some specific types.
- Every *date* can be modified to "now", with a **left click** on the blue clock 🕥 :

![edit-obj-prop-date](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/properties/date.png)

- Every *Uuid* (like in DOR) can be generated randomly (⚠️ if the field is empty) with a **left click** on the button representing a pen writting on a paper. And if the field contains a *Uuid* corresponding to an object present in the workspace, the eye 👁️ button will open a new *object view* tab of the target object.

![edit-obj-prop-date](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/properties/enumeration_dor_uuid.png)

- Energyml model contains enumerations. The field that must have these specific values are shown as list, like the *LineRole* in *PolylineSetRepresentation* (Resqml) :

![edit-obj-prop-date](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/properties/enumeration_polylineset_linerole.png)

- Some specific enumerations in the energyml model can be "extended". These enumerations are names "Ext" in *XSD* models. The Webstudio can handle this specificity with specific list vue. The "Ext" list contains a green option "(Add Element)". This option allows to enter any text value. Here is an example for *Existence* in *PolylineSetRepresentation* (Resqml version >= 2.2dev3)

![edit-obj-prop-date](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/properties/enumeration_polylineset_existence_ext_type.png)





