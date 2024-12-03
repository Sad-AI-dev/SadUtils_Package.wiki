# Popup Button Data
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Data/UI/Popup/PopupButtonData.cs)  
*class in: `SadUtils.UI`*

## Description
Abstract base class containing instructions for constructing a button on a [Popup](popup) object.  
See the [Popup System](popupSystem) page for an example.

## Properties

- *public* *abstract* **Type** *string* { get }  
Determines the type of button this data represents.  
Can be used in custom pattern matching logic.

- *public* *abstract* **callback** *Action* { get }  
The Action which will be invoked by the [Popup](popup) object when the associated button is pressed.
