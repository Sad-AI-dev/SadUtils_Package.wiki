# Enumerator Extensions
[Home](home) | [Source](https://github.com/Sad-AI-dev/SadUtils_Package/blob/main/Runtime/Data/Extensions/EnumerableExtensions.cs)  
*class in: `SadUtils`*

## Description
Static class containing implementations for `IEnumerable<T>` extension methods.

## Public Methods

- *static* **ToArray\<T\>**(source *this IEnumerable\<T\>*) returns *T[]*  
Converts the *source* IEnumerable\<T\> to T\[\].  
Acts as an alternative to `System.Linq.Enumerable.ToArray` \([Source](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.toarray?view=net-9.0)\).  

Example:  
```cs
IEnumerable<int> myIEnumerable = new List<int>() { 5, 18, -3, 201 };

int[] myIntArray = myIEnumerable.ToArray();

// myIntArray = [ 5, 18, -3, 201 ]
```

- *static* **Count**(source *this IEnumerable\<T\>*) returns *int*  
Returns the number of entries in this `IEnumerable`.  
Similar to the implementation in `System.Linq.Enumerable.Count` \([Source](https://learn.microsoft.com/nl-be/dotnet/api/system.linq.enumerable.count?view=netframework-4.7)\). 

Example:
```cs
IEnumerable<int> myIEnumerable = new List<int>() { 5, 18, -3, 201 };

int count = myIEnumerable.Count();

Debug.Log(count);
// output: 4
```
