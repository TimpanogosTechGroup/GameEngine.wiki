The Registry is a static class aimed at allowing certain instances of objects to be globally visible. This gets rid of needing to excessively pass objects around through function parameters.


***
 ### What is the Registry
***

The Registry is a global registration of variables that can be used throughout the code without the need to explicitly passes the variable through a function. Some examples of using the Registry would be in rendering. The Render Engine instance is not passed around the Game Engine code. It can either be accessed through direct access to the Game Engine or can be accessed through the Registry.


***
### How to Use the Registry
***

The Registry has a simple intuitive API, and since it is a static class you can very easily add instances of your own and get previously entered instances.

## Getting Registered Entry's

`Registry::GetEntry<[class type]>::GetRegistryEntry(const char* [name of the entry]);`

This function is defined as a template function, 