[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/View/UI/Popup/PopupFactory.cs)
# Popup Factory
*class in: `SadUtils.UI`*

## Description
Factory pattern for constructing [PopupData](popupData) objects.

Example:
```cs
// This creates a popup with the title "My Title".
PopupData data = new PopupFactory()
	.AddTitle("My Title")
	.Build();
```

## Public Methods

- **AddTitle**(title *string*) returns *PopupFactory*  
Adds a title to the popup.  
Returns a reference to this object.

- **AddContents**(contents *params [PopupContentData\[\]](popupContentData)*) returns *PopupFactory*  
Adds content to the popup based on the given *contents*.  
May be called multiple times for the same object.  
Returns a reference to this object.

- **AddContents**(contents *IEnumerable\<[PopupContentData](popupContentData)\>*) returns *PopupFactory*  
Adds content to the popup based on the given *contents*.  
May be called multiple times for the same object.  
Returns a reference to this object.

- **AddButtons**(buttons *params [PopupButtonData](popupButtonData)\[\]*) returns *PopupFactory*  
Adds response buttons to the popup based on the given *buttons*.  
May be called multiple times for the same object.  
Returns a reference to this object.

- **AddButtons**(buttons *IEnumerable\<[PopupButonData](popupButtonData)\>*) returns *PopupFactory*  
Adds response buttons to the popup based on the given *buttons*.  
May be called multiple times for the same object.  
Returns a reference to this object.

- **AddLifeTime**(lifeTime *float*, onLifeTimeExpire *Action* = *null*) returns *PopupFactory*  
Sets a timer on the popup equal to *lifeTime* seconds.  
Once the timer expires, the [Popup](popup) should destroy itself.  
Returns a reference to this object.

- **Build**() returns *[PopupData](popupData)*  
Builds a new [PopupData](popupData) object using the configured settings.
