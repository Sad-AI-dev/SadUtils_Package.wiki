# Disable Behaviour
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/UI/TabController.cs)  
*enum in: `SadUtils.UI`*  
*parent class: [Tab Controller](tabController)*

## Description
The different behaviours that the [Tab Controller](tabController) can use.  

## Values

- **Reset** = 0  
Resets the current tab to the [Tab Controller's](tabController) *defaultTabIndex*.

- **None** = 1  
The [Tab Controller](tabController) does not react to being disabled.

- **Retain** = 2  
The [Tab Controller](tabController) retains the current active tab between play sessions.  
This is achieved by storing and loading the current active tab through player prefs.  
The name of the value will be stored under is the name of the game object with a constant suffix added to it.  
This is suffix is: `_defaultTab`.
