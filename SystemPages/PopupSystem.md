[Home](home)
# Popup System
The popup system is a system for displaying popup prompts.  
The intent of the system is to allow any pure C# script to create and display popups and react to the user's response.  
The behaviour of constructing and displaying of popups should be defined by inheriting from scripts in the system.

For a reference on how to define such custom behaviour, see the [How To: Create Custom Popup Behaviour](howToPopupSystem) Article.

## Architecture overview
The system constists of 3 behaviour classes and 3 data classes.  
Listed below are the responsibilities of each class and their relationships to the other classes.

- **[Popup](popup)**  
Constructs the visuals of a popup using the given [Popup Data](popupData).  
Is created and managed by the [Popup Manager](popupManager).  
Needs to be overwritten with custom behaviour.

- **[Popup Factory](popupFactory)**  
Used to construct a [Popup Data](popupData) object.  
Can be created and used by any script. Is passed to the [Popup Manager](popupManager) to show a new popup.

- **[Popup Manager](popupManager)**  
A singleton accessable from any script.  
Responsible for creating, managing and destroying [Popup](popup) objects.  
Can be overwritten to define custom behaviour.

**Data Classes**
- **[Popup Data](popupData)**  
Contains all data required to construct popup visuals.  
Used by the [Popup Manager](popupManager) to construct popups.

3 data categories are used when constructing a popup:
1. Title
A piece of text, typically displayed at the top of a popup.  
This data is always stored as a *string* value.

2. Contents
The main section of the popup.  
This data is stored as a collection of [Popup Content Data](popupContentData) objects.  
These objects contain a *Type* field, which can be used for custom pattern matching logic.

3. Response Buttons
Buttons that represent response options for the Player, typically displayed at the bottom of the popup.  
Pressing any response button should typically destroy the popup they belong to.  
This data is stored as a collection of [Popup Button Data](popupButtonData) objects.  
These objects contain a *Type* and *callback* field.  
The *Type* field can be used for custom pattern matching logic.  
The *callback* represent the action that should be invoked when the response button is pressed by the player.

- **[Popup Content Data](popupContentData)**  
Contains data about a content element of a [Popup](popup) object.  
Needs to be overwritten with custom behaviour.

- **[Popup Button Data](popupButtonData)**  
Contains data about a response button of a [Popup](popup) object.  
Needs to be overwritten with custom behaviour.
