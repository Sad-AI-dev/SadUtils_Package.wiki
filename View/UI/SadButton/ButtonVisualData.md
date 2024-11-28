# Button Visual Data
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/UI/Types/ButtonVisualData.cs)  
*class in: `SadUtils.UI`*

## Description
Contains data to be used when the [Sad Button](sadButton) transitions to a new state.  

## Constructors

- **ButtonVisualData**(transitionTrigger *string*)
Creates a new Button Visual Data with default values.  
*transitionTrigger* will be set to the given *transitionTrigger*.

## Properties

- *public* **color** *Color*  
The color that the button's target image should transition to.  
Only used when the *ColorTint* [Button Transition](buttonTransition) is enabled.

- *public* **colorTransitionDuration** *float*  
The duration of the target image's color transition.  
Only used when the *ColorTint* [Button Transition](buttonTransition) is enabled.

- *public* **sprite** *Sprite*  
The sprite which the target image should be changed to.  
Only used when the *SpriteSwap* [Button Transition](buttonTransition) is enabled.

- *public* **transitionTrigger** *string*  
Name of the trigger that should be set on the target animator.

- *public* **TriggerHash** *int* { get }  
Hash for the trigger that should be set on the target animator.  
Only used when the *Animation* [Button Transition](buttonTransition) is enabled.

- *public* **text** *string*  
Text that the target text should change to.  
Only used when the *TextSwap* [Button Transition](buttonTransition) is enabled.

- *public* **textColor** *Color*  
The color that the button's target text should transition to.  
Only used when the *TextColorTint* [Button Transition](buttonTransition) is enabled.

- *public* **textColorTransitionDuration** *float*  
The duration of the target text's color transition.  
Only used when the *TextColorTint* [Button Transition](buttonTransition) is enabled.

- *public* **ignoreTimeScale** *bool*  
Determines if a [Button Transition](buttonTransition) should ignore Unity's `Time.timeScale` value.  
Only used when the *ColorTint* or *TextColorTint* [Button Transition](buttonTransition) is enabled.

## Public Methods

- **CalculateTriggerHash**()  
Calculates the has for *transitionTrigger* and stores it as *TriggerHash*.
