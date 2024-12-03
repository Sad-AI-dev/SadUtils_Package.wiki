[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Data/UI/Popup/PopupData.cs)
# Popup Data
*struct in: `SadUtils.UI`*

## Description
Data struct containing instructions for constructing a [Popup](popup) object.

## Properties

- *public* **hasTitle** *bool*  
Determines if the [Popup](popup) object should have a title.

- *public* **title** *string*  
The title that the [Popup](popup) object should have.

- *public* **contents** *[PopupContentData](popupContentData)\[\]*  
The contents that the [Popup](popup) object should have.

- *public* **buttons** *[PopupButtonData](popupButtonData)\[\]*  
The buttons that the [Popup](popup) object should have.

- *public* **hasLifeTime** *bool*  
Determines if the [Popup](popup) object should destroy itself after *lifeTime* in seconds.

- *public* **lifeTime** *float*  
The time, in seconds, before the [Popup](popup) object should destroy itself.

- *public* **hasLifeTimeResponse** *bool*  
Determines if the [Popup](popup) object should invoke an event after *lifeTime* runs out.

- *public* **onLifeTimeExpire** *Action*  
The event to be invoked once *lifeTime* runs out.
