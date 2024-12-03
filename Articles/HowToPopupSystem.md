[Home](home)
# How To: Create Custom Popup Behaviour
The Sad Utils package includes a system for creating popups.  
This system can be expanded upon with custom behaviour.  
The below example shows off how to integrate custom behaviour into the popup system and some simple logic for constructing a custom popup.

## Creating a custom popup
When creating custom logic for displaying a popup, start by creating a new C# script inhering from the `Popup` class, like this:
```cs
using SadUtils.UI

public class MyPopup : Popup 
{
	public override void Construct(PopupData data)
	{
		// Custom logic will go here
		throw new System.NotImplementedException();
	}
}
```

The `Construct` method will be called by the [Popup Manager](popupManager) in your scene.  

To create a popup, start by placing an object with a [Popup Manager](popupManager) component into the scene.  
After this, create a new prefab with your custom popup component and assign it as the default popup prefab in the popup manager.  
Finally, call the following method on any class:

```cs
// This function creates a sample popup with the title: "my title"
public void ShowPopup()
{
	// Create the data for the popup
	PopupData data = new PopupFactory()
		.AddTitle("my title")
		.Build();

	// Send the data to the popup manager to construct the popup
	PopupManager.Instance.ShowPopup(data);
}
```

Once called, this executes the `Construct` method on a newly created popup.  
From here, custom behaviour can be defined to display the given data.

## Defining custom data

## Full code example

## Prefab Example
