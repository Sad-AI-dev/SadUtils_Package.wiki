# Singleton<T>
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Model/Singleton.cs)  
*class in: `SadUtils`*  
*Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*  

## Description
A default implementation for the a Singleton pattern.

## Properties

- *public* *static* **Instance** *T* { get }  
Returns a reference to the component.

- *public* *static* **WaitForInstance** *WaitUntil* { get }  
Returns a *WaitUntil* reference, which will wait until an instance of this class is created.

- *public* *static* **HasInstance** *bool* { get }  
Returns if an instance of this class exists.

## Protected Methods

- *abstract* **Awake**()  
When inheriting from this class, this function must be implemented.  
This function should call *SetInstance* when implemented.

- **SetInstance**(instance *T*)  
Sets the instance if none has been set.  
Otherwise, destroys the object.

## Developer Notes
This class aims to remove some boilerplate code when creating scripts that follow the singleton pattern.  
To made use of this class, a custom singleton should inherit from this class.  

```cs
public class MySingleton : Singleton<MySingleton>
{
  protected override void Awake()
  {
    SetInstance(this);
  }
}
```
