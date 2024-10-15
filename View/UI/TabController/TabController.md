# Tab Controller
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/UI/TabController.cs)  
*class in: `SadUtils.UI`*  
*Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*  

## Description
Controller for UI elements which should be hidden or shown based on selected buttons.

## Properties

- *private* **tabButtons** *[SadButton](sadButton)[]*  
The buttons which should control which tab content is visible.

- *private* **tabContents** *GameObject[]*  
The containers which should be enabled / disabled to show / hide tab contents.

- *private* **defaultTabIndex** *int*  
The index of the tab that should be visible when this object is loaded.

- *private* **disableBehaviour** *[DisableBehaviour](disableBehaviour)*  
Determines how the script should react to being disabled.

## Public Methods

- **SwitchTab**(targetIndex *int*)  
Switches the shown tab to the *targetIndex*.
