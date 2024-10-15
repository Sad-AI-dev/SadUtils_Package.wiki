# Sad Button
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/UI/SadButton.cs)  
*class in: `SadUtils.UI`*  
*Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*  
*Implements interfaces: [IPointerEnterHandler](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/api/UnityEngine.EventSystems.IPointerEnterHandler.html),*
 *[IPointerExitHandler](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/api/UnityEngine.EventSystems.IPointerExitHandler.html),*
 *[IPointerDownHandler](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/api/UnityEngine.EventSystems.IPointerDownHandler.html),*
 *[IPointerUpHandler](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/api/UnityEngine.EventSystems.IPointerUpHandler.html)*

## Description
A custom implementation replacing the build-in Unity [Button](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-Button.html) class.  
This version of the button sports some additional features and makes it easier to control through external scripts.

## Properties

- *private* **interactable** *bool*  
Determines if the button can be interacted with.  
When set to *False*, the button will enter the *Disabled* [ButtonState](buttonState).  

To read this value, use *IsInteractable*.  
To write to this value, use *SetInteractable*.

- *private* **frozen** *bool*  
Determines if the button should visually update.  
When set to *False*, the button is prevented from visually changing.  
When set to *True*, the button will immediately visually update to match the current state.  

To read this value, use *IsFrozen*.  
To write to this value, use *SetFrozen*.

- *private* **transitions** *[ButtonTransition](buttonTransition)*  
Determines which transitions are used when the button's state changes.  
Multiple transitions can be used at the same time.  

Enabled transitions cannot be changed during runtime.  
To read this value, use *IsTransitionEnabled*.

- *private* **targetImage** *Image*  
The image that will be modified during transitions.  
Only used when the *ColorTint* or *SpriteSwap* [ButtonTransition](buttonTransition) is enabled.

- *private* **targetAnimator** *Animator*  
The animator that will be triggered during transitions.  
Only used when the *Animation* [ButtonTransition](buttonTransition) is enabled.

- *private* **targetText** *TMP_Text*  
The text element that will be modified during transitions.  
Only used when the *TextSwap* or *TextColorTint* [ButtonTransition](buttonTransition) is enabled.

- *private* **visualDataDict** *[UnityDictionary](unityDictionary)<[ButtonState](buttonState), [ButtonVisualData](buttonVisualData)>*  
Stores data related to the button's visuals for each state.  
See the [ButtonVisualData](buttonVisualData) page for more details.  

This dictionary will (and should) always have 5 entries, 1 for each [ButtonState](buttonState).  

This data cannot be read or written to during runtime.

- *private* **onClick** *UnityEvent*  
Unity Event which is invoked when the button is clicked.

- *public* *event* **OnClick** *Action<SadButton>*  
Event which is invoked when the button is clicked.  
Passes the button clicked as a parameter in the event.

## Public Methods

- **SetInteractable**(isInteractable *bool*)  
Sets the *interactable* value to *isInteractabel*.  
Immediately updates the button state when called.

- **SetFrozen**(isFrozen *bool*)  
Sets the *frozen* value to *isFrozen*.  
Immediately performs a visual update if *isFrozen* is *False*.

- **IsInteractable**() returns *bool*  
Returns the value of *interactable*.

- **IsFrozen**() returns *bool*  
Returns the value of *frozen*.

- **SetState**(stateToSet *[ButtonState](buttonState)*, forceUpdateVisuals *bool* = *False*)  
Forces the state of the button to be *stateToSet*.  
When *forceUpdateVisuals* is set to *True*, the button will perform a visual update, ignoring the *frozen* value.

- **IsTransitionEnabled**(transitionType *[ButtonTransition](buttonTransition)*) returns *bool*  
Returns *True* if the *transitionType* is enabled, otherwise returns *False*.

- **IsAnyTransitionEnabled**()  
Returns *True* if any transition is enabled.  
If none are enabled, returns *False*.

### Inherited Public Methods

- **OnPointerEnter**(eventData *PointerEventData*)  
Called when the pointer starts to hover over the button.

- **OnPointerExit**(eventData *PointerEventData*)  
Called when the pointer stops hovering over the button.

- **OnPointerDown**(eventData *PointerEventData*)  
Called when the left mouse button is pressed down.

- **OnPointerUp**(eventData *PointerEventData*)  
Called when the left mouse button is released.

## Protected Methods

- *virtual* **UpdateState**()  
Called whenever the button should update its state.

- **UpdateVisuals**(forceUpdate *bool* = *False*)  
Called whenever the button should visually update.  
When *forceUpdate* is set to *True*, the *frozen* value will be ignored.

- *virtual **Reset**()  
Called by Unity.  
This function is primarily used to set the default values for the *visualDataDict* dictionary.
