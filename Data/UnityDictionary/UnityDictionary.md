# Unity Dictionary<Key, Value>
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Data/UnityDictionary.cs)  
*class in: `SadUtils`*  
*Implements interfaces: [IDictionary](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2?view=net-8.0),
 [ISerializationCallbackReceiver](https://docs.unity3d.com/ScriptReference/ISerializationCallbackReceiver.html)*

## Description
The Unity Dictionary is a dictionary which serializes to the Unity editor.  
This allows for seamlessly integrating dictionaries into the Unity workflow.  

The Unity Dictionary can be directly casted to and from a C# dictionary of the same types.  
Casting to a Unity Dictionary in this way allocates memory.

## Constructors

- **UnityDictionary**()  
Creates a new empty dictionary.

- **UnityDictionary**(dictionary *Dictionary<Key, Value>*)  
Creates a new dictionary and copies the values of the given *dictionary*.

## Properties

- *private* **dictionary** *List<[Pair](pair)>*  
Serialized contents of the dictionary, which is shown in the editor.

### Inherited Properties

- *public* **Count** *int* { get }  
Returns the number of entries present in the dictionary.

- *public* **Keys** *ICollection\<Key\>* { get }  
Returns a collection containing the keys from each pair present in the dictionary.

- *public* **Value** *ICollection\<Value\>* { get }  
Returns a collection containing the values from each pair present in the dictionary.

- *public* **IsReadOnly** *bool* { get }  
Returns *False*.

## Public Methods
### Inherited Public Methods

- **Add**(key *Key*, value *Value*)  
Adds a new [Pair](pair) to the dictionary with the given *key* and *value*.  
An exception will be thrown if the given *key* is *null*.  
An exception will be thrown if the given *key* already exists within the dictionary.

- **Add**(pair *KeyValuePair<Key, Value>*)  
Adds a new [Pair](pair) to the dictionary by copying the *pair*.  
An exception will be thrown if the given *pair* has a key equal to *null*.  
An exception will be thrown if the given *pair* has a key which already exists within the dictionary.

- **Remove**(key *Key*) returns *bool*  
Removes a [Pair](pair) from the dictionary if one with a matching key exists.  
Returns *True* if a matching key is found, otherwise returns *False*.

- **Remove**(pair *KeyValuePair\<Key, Value\>*) returns *bool*  
Removes a [Pair](pair) from the dictionary if one with a matching key from the given *pair* exists.  
Returns *True* if a matching key is found, otherwise returns *False*.

- **Clear**()  
Clears the dictionary.

- **Contains**(pair *KeyValuePair<Key, Value>*) returns *bool*  
Returns *True* if the dictionary contains a [Pair](pair) which matches the values of *pair*.  
Otherwise returns *False*.

- **ContainsKey**(key *Key*) returns *bool*  
Returns *True* if the dictionary contains a [Pair](pair) with a key equal to *key*.  
Otherwise returns *False*.

- **ContainsValue**(value *Value*) returns *bool*  
Returns *True* if the dictionary contains a [Pair](pair) with a value equal to *value*.  
Otherwise returns *False*.

- **TryGetValue**(key *Key*, out value *Value*) returns *bool*  
Returns *True* if the dictionary contains a [Pair](pair) with a key equal to *key*.  
Otherwise returns *False*.  
If a matching key is found, *value* is set to the value of the matching [Pair](pair).  
Otherwise, *value* is set to *default*.

- **CopyTo**(array *KeyValuePair<Key, Value>[]*, arrayIndex *int*)  
Copies the values of the dictionary to the given *array*.  
Starts copying from the given *arrayIndex*.

- **GetEnumerator**() returns *IEnumerator<KeyValuePair<Key, Value>>*  
Returns the internal *IEnumerator*.

## Developer Notes
The Unity Dictionary was designed so that, when working with it, 
it should feel identical to working with a standard C# dictionary.
