# Pair<Key, Value>
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Data/UnityDictionary.cs)  
*struct in: `SadUtils`*

## Description
Internal struct used by the [UnityDictionary](unityDictionary).  
Closely resembles the C# [KeyValuePair](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-8.0).

## Constructors

- **Pair**(key *Key*, value *Value*)  
Creates a new pair with a *key* and *value*.

- **Pair**(pair *KeyValuePair<Key, Value>*)  
Creates a new pair and copies the values of the given *pair*.

## Properties

- *public* **key** *Key*  
The identifying key of the pair.

- *public* **value** *Value*  
The value connected to the *key* of the pair.
