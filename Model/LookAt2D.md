# Look At 2D
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Model/LookAt2D.cs)  
*class in: `SadUtils`*

## Description
A utility scripts for making 2D objects look at other objects.

## Public Methods

- *static* **GetLookAtRotation**(origin *Vector3*, target *Vector3*) returns *Quaternion*  
Calculates the rotation resulting in the positive x of a transform placed at *origin*
 looking towards the *target*.  
This calculation ignores the z dimension.

- *static* **GetLookAtRotation**(origin *Transform*, position *Vector3*) returns *Quaternion*  
Calculates the rotation resulting in the positive x of the *origin*
 looking towards the *position* when applied to the *origin*.  
This calculation ignores the z dimension.  

- *static* **GetLookAtRotation**(origin *Transform*, target *Transform*) returns *Quaternion*  
Calculates the rotation resulting in the positive x of the *origin*
 looking towards the *target* when applied to the *origin*.  
This calculation ignores the z dimension.

- *static* **GetLookAtRotation**(origin *Transform*, target *RectTransform*, camera *Camera* = *null*) returns *Quaternion*
Calculates the rotation resulting in the positive x of the *origin*
 looking towards the *target* when looking through the *camera*
 when applied to the *origin*.  
This calculation ignores the z dimension.  
When the *camera* is *null*, *Camera.main* will be used.  

- *static* **GetLookAtMouseRotation**(origin *Transform*, camera *Camera* = *null*) returns *Quaternion*  
Calculates the rotation resulting in the positive x of the *origin*
 looking towards the mouse when looking through the *camera*
 when applied to the *origin*.  
This calculation ignores the z dimension.  
When the *camera* is *null*, *Camera.main* will be used.

## Developer Notes
When working with functions in this class which require a *Camera*,
 it is recommended to cache and supply *Camera.main* instead of letting the script
 fetch it internally, as it will yield better performance.
