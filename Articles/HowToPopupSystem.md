[Home](home)
# How To: Create Custom Popup Behaviour
The Sad Utils package includes a system for creating popups: [The Popup System](popupSystem).  
This system can be expanded upon with custom behaviour.  
The below example shows off how to integrate custom behaviour into the popup system and some simple logic for constructing a custom popup.

## Creating a custom popup
When creating custom logic for displaying a [Popup](popup), start by creating a new C# script inhering from the `Popup` class, like this:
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

## Defining custom popup data
The [Popup System](popupSystem) uses 2 data types during popup construction: [Popup Content Data](popupContentData) and [Popup Button Data](popupButtonData).  
The [Popup Content Data](popupContentData) defines an instance of content to be placed in the popup.  
The [Popup Button Data](popupButtonData) defines a response button to be attached to the popup.

To define custom content data, create a new C# script inheriting from the `PopupContentData` class.  
Below is an example:
```cs
// This class defines a piece of text to be displayed as content in a popup
public class MyPopupContentData : PopupContentData
{
	// This field must be overwritten.
	// The value doesn't matter for this example.
	public override string Type => "text";

	public readonly string text;

	// Custom constructor for ease of use.
	public MyPopupContentData(string text)
	{
		// Define text value.
		this.text = text;
	}
}
```

To make use of this class when creating a new popup, use an instance of this the `MyPopupContentData` class in the [Popup Factory](popupFactory).  
Example:
```cs
// This function can by on any class.
// The function creates a sample popup with title "my title" and text content of "my content text".
public void ShowPopup()
{
	// Create the data for the popup
	PopupData data = new PopupFactory()
		.AddTitle("my title")
		.AddContents(new MyPopupContentData("my content text"))
		.Build();

	// Send the data to the popup manager to construct the popup
	PopupManager.Instance.ShowPopup(data);
}
```

Defining custon [Popup Button Data](popupButtonData) works similarly, with 1 difference:  
A class inheriting from the `PopupButtonData` class must define a `Callback` Action, which will be invoked with the response button is pressed.  
Example:
```cs
// This class defines a response button with a piece of text
public class MyPopupButtonData : PopupButtonData
{
	// This field must be overwritten.
	// The value doesn't matter for this example.
	public override string Type => "text button";

	// This field must be overwritten.
	public override Action Callback => callback;
	private readonly Action callback;

	// String to be displayed on the button.
	public readonly string text;

	public MyPopupButtonData(Action callback, string text)
	{
		this.callback = callback;
		this.text = text;
	}
}
```

To create a popup with a button using `MyPopupButtonData`, attach an instance to the popup using the [Popup Factory](popupFactory).  
Example:
```cs
// This function can by on any class.
// The function creates a sample popup with title "my title".
// It also attaches a button with text "my button", which logs "I was pressed" in the console when pressed.
public void ShowPopup()
{
	// Create the data for the popup
	PopupData data = new PopupFactory()
		.AddTitle("my title")
		.AddButtons(new MyPopupButtonData(
			() => Debug.Log("I was pressed"),
			"my button"))
		.Build();

	// Send the data to the popup manager to construct the popup
	PopupManager.Instance.ShowPopup(data);
}
```

## Creating a custom Popup Manager
A custom [Popup Manager](popupManager) can be created by making a C# script inherit from the `PopupManager` class.  
This class has access to the following properties:

- `Action<Popup> OnShowPopup`
	- An event which needs to be invoked when a new popup is shown.
- `Action OnHidePopup`
	- An event which needs to be invoked when a popup is destroyed or hidden.  
When switching popups, this event should be called first.
- `Transform popupHolder`
	- A transform which should be used as the parent for instantiated popups.
- `Popup defaultPopupPrefab`
	- The popup prefab that should be used when none is specified.
- `Popup activePopup`
	- The currently shown popup.

The class can overwrite the following methods:

- `Awake()`
	- Unity method called on object creation.  
	Default implementation simply calls the `SetInstance` method from the [Singleton](singleton) class.
- `ShowPopup(Popup prefab, PopupData data)`
	- Method called to create a new popup.  
	Default implementation destroys the `activePopup` object if it exists and then instantiates a new one using the given prefab and data.
	- The `ShowPopup(PopupData data)` method calls this method using the `defaultPopupPrefab`.
- `DestroyActivePopup()`
	- Method called to destroy the current popup.
	Default implementation destroy the `activePopup` object.

## Custom prefab example implementation
Below is an example of a custom popup system implementation.

### Example code
**Custom Data Classes**
This script defines content data of either text or a spacer.
```cs
using SadUtils.UI;

public enum MyPopupContentType
{
    Text,
    Spacer,
}

public class MyPopupContentData : PopupContentData
{
    public override string Type => type.ToString();
    private readonly MyPopupContentType type;

    public readonly string text;
    public readonly float spacerSize;

    public MyPopupContentData(
        string text)
    {
        type = MyPopupContentType.Text;
        this.text = text;
    }

    public MyPopupContentData(
        float spacerSize)
    {
        type = MyPopupContentType.Spacer;
        this.spacerSize = spacerSize;
    }
}

```

This script defines data for a button with some text.
```cs
using SadUtils.UI;
using System;

public class MyPopupButtonData : PopupButtonData
{
    public override string Type => "default";

    public override Action Callback => callback;
    private readonly Action callback;

    public readonly string text;

    public MyPopupButtonData(
        Action callback,
        string text)
    {
        this.callback = callback;
        this.text = text;
    }
}
```

**Popup Shower Class**
This script creates a popup when the `ShowPopup()` method is called using the parameters defined in the inspector.
```cs
using SadUtils.UI;
using System.Collections.Generic;
using UnityEngine;

public class TestPopupShower : MonoBehaviour
{
    [SerializeField] private string title;
    [SerializeField] private float lifeTime;

    [Space]
    [SerializeField] private string[] textContents;
    [SerializeField] private float[] spacerContents;
    [SerializeField] private string[] buttonLabels;

    public void ShowPopup()
    {
        PopupData data = GetPopupData();
        PopupManager.Instance.ShowPopup(data);
    }

    private PopupData GetPopupData()
    {
        List<MyPopupContentData> contents = new();
        List<MyPopupButtonData> buttons = new();

        foreach (string s in textContents)
            contents.Add(new(s));

        foreach (float f in spacerContents)
            contents.Add(new(f));

        foreach (string s in buttonLabels)
        {
            string label = s;
            buttons.Add(new(() => HandleCallback(label), s));
        }

        return new PopupFactory()
            .AddTitle(title)
            .AddContents(contents)
            .AddButtons(buttons)
            .AddLifeTime(lifeTime)
            .Build();
    }

    private void HandleCallback(string buttonLabel)
    {
        Debug.Log($"Pushed button with label: {buttonLabel}");
    }
}

```

**Custom Popup Class**
This script is a custom implementation of constructing a [Popup](popup) object using the given [Popup Data](popupData).
```cs
using SadUtils.UI;
using System;
using System.Collections;
using TMPro;
using UnityEngine;

public class MyPopup : Popup
{
    [SerializeField] private TMP_Text titleLabel;

    [SerializeField] private Transform contentHolder;
    [SerializeField] private Transform buttonHolder;

    [Header("Prefabs")]
    [SerializeField] private SadButton buttonPrefab;
    [SerializeField] private GameObject textPrefab;
    [SerializeField] private RectTransform spacerPrefab;

    public override void Construct(PopupData data)
    {
        if (data.hasTitle)
            SetTitle(data.title);

        foreach (PopupContentData contentData in data.contents)
            CreateContent(contentData);

        foreach (PopupButtonData buttonData in data.buttons)
            CreateButton(buttonData);

        if (data.hasLifeTime)
            DestroySelfAfterDelay(data);
    }

    private void SetTitle(string title)
    {
        titleLabel.text = title;
    }

    private void CreateContent(PopupContentData content)
    {
        Enum.TryParse(content.Type, out MyPopupContentType type);

        switch (type)
        {
            case MyPopupContentType.Text:
                CreateTextContent(content as MyPopupContentData);
                break;

            case MyPopupContentType.Spacer:
                CreateSpacerContent(content as MyPopupContentData);
                break;
        }
    }

    private void CreateTextContent(MyPopupContentData content)
    {
        GameObject textObj = Instantiate(textPrefab, contentHolder);
        TMP_Text label = textObj.GetComponentInChildren<TMP_Text>();

        label.text = content.text;
    }

    private void CreateSpacerContent(MyPopupContentData content)
    {
        RectTransform rt = Instantiate(spacerPrefab);
        rt.sizeDelta = new(rt.sizeDelta.x, content.spacerSize);

        // Ensure object is correct size before adding to content holder
        rt.SetParent(contentHolder);
    }

    private void CreateButton(PopupButtonData button)
    {
        SadButton spawnedButton = Instantiate(buttonPrefab, buttonHolder);
        spawnedButton.OnClick += button.Callback;
        spawnedButton.OnClick += () => PopupManager.Instance.DestroyActivePopup();

        if (button.Type != "default")
            return;

        MyPopupButtonData buttonData = button as MyPopupButtonData;

        TMP_Text label = spawnedButton.GetComponentInChildren<TMP_Text>();
        label.text = buttonData.text;
    }

    private void DestroySelfAfterDelay(PopupData data)
    {
        StartCoroutine(DestroySelfCo(data));
    }

    private IEnumerator DestroySelfCo(PopupData data)
    {
        yield return new WaitForSeconds(data.lifeTime);

        data.onLifeTimeExpire?.Invoke();
        PopupManager.Instance.DestroyActivePopup();
    }
}

```

### Example prefab
The above code is used with the following prefabs:

**Popup Content Prefabs**
Prefab for empty space content elements.
```
[SpacerContent]
- Rect Transform
    Height: 100
```

Prefab for text content elements.
```
[TextContent]
- Rect Transform

- Content Size Fitter
    Vertical Fit: Preferred Size

- Vertical Layout Group
    Control Child Size: [X] width  [X] height
    Child Force Expand: [X] width  [X] height
|
|---[Text]
|   - TextMeshPro Text
```

**Popup Response Button Prefab**
Prefab for popup response buttons
```
[PopupResponseButton]
- Rect Transform

- Image

- Sad Button
|
|---[Text]
|   - TextMeshPro Text
```

**Popup Prefab**
Prefab for popups
```
[Popup]
- Rect Transform

- MyPopup
    Title Label: [Title]
    Content Holder: [Contents]
    Button Holder: [Buttons]

- Content Size Fitter
    Vertical Fit: Min Size

- Vertical Layout Group
    Child Alignment: Upper Center
    Control Child Size: [X] width  [ ] height
    Force Child Expand: [X] width  [ ] height
|
|---[BG]
|   - Rect Transform
|       Anchor Presets: Stretch, Stretch
|
|   - Image
|
|   - Layout Element
|       Ignore Layout: [X]
|
|---[Title]
|   - TextMeshPro Text
|
|---[Contents]
|   - Vertical Layout Group
|       Child Alignment: Upper Center
|       Control Child Size: [X] width  [ ] height
|       Force Child Expand: [X] width  [X] height
|
|---[Buttons]
|   - Rect Transform
|       Anchor Presets: Bottom, Stretch
|
|   - Layout Element
|       Ignore Layout: [X]
|
|   - Horizontal Layout Group
|       Child Alignment: Upper Center
|       Control Child Size: [ ] width  [X] height
|       Force Child Expand: [ ] width  [X] height
```
