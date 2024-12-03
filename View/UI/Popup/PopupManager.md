# Popup Manager
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/View/UI/Popup/PopupManager.cs)  
*class in: `SadUtils.UI`*  
*Inherits from: [Singleton](singleton)*

## Description
Singleton used to keep track of existing popup objects and create new ones.  

## Properties

- *public* **OnShowPopup** *Action\<[Popup](popup)\>*  
Event invoked when the manager shows a new [Popup](popup) object.

- *public* **OnHidePopup** *Action*  
Event invoked when the manager removes a currently shown [Popup](popup) object.

- *protected* **popupHolder** *Transform*  
Parent object that should be used when spawning new [Popup](popup) projects.

- *protected* **defaultPopupPrefab** *[Popup](popup)*  
Prefab that will be instantiated when no prefab is provided in the *ShowPopup* method.

- *protected* **activePopup** *[Popup](popup)*  
The current shown [Popup](popup) object. Returns *null* when no popup is currently shown.

## Public Methods

- **ShowPopup**(data *[PopupData](popupData)*)  
Calls the *ShowPopup* method using the *default popup prefab*.

- *virtual* **ShowPopup**(prefab *[Popup](popup)*, data *[PopupData](popupData)*)  
Instantiates a new [Popup](popup) object using the given *prefab*.  
Calls the *Construct* method on the instantiated object using the given *data*.

- *virtual* **DestroyActivePopup**()  
Destroys the currently active [Popup](popup).

- **TryGetActivePopup**(popup *out [Popup](popup)*) returns *bool*  
Sets *popup* to the *activePopup*.  
Returns *True* if that values is not `null`, else returns *False*.

## Developer Notes
This script is highly custimizable, take notice of the virtual methods.  
The default behaviour is the simplest implementation, but many more complicated behaviours can be build upon it.
