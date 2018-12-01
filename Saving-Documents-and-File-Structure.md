## Workspace
When opening a document, no matter if Field, Color Repository or Master Plan, you have to ask the `Workspace` to open the object. The workspace keeps track of all opened files, for faster access and validity checks.

The Workspace itself is just a `List<Tuple<string, IWorkspaceLoadable>>` of references of opened files and their absolute path.

Opening files is possible with their absolute path and their relative path, relative to the `root_path` of the Workspace.

Changing the root path causes the document list of the workspace to clear.

## Different Types of Documents and their opening mechanisms
All files that should be registered in the Workspace have to implement the interface `IWorkspaceLoadable`. The interface is actually empty, it just serves as a wrapper for all egligible document types. Those documents are opened by calling the generic static method `Workspace.Load<T>`. If the document is already opened, the reference to the object is returned, else the document is opened and added to the Workspace. 
An interesting property of the serializer is the following: Even with inherited objects, it understands the exact type and uses its appropriate (de)serializer. So calling `Workspace.Load<IDominoProvider>()` for a `FieldDocument` file, you will get a `FieldDocument` object.

**Important notice:** Nothing is removed from the workspace automatically. This may lead to memory leaks if tabs are not properly closed.

Object file types have a property `counts[]` that can be accessed without loading the entire file, thanks to ProtoBufs properties. In order to allow this, the document must implement `IWorkspaceColorListLoadable`. Then, you can load the color list by calling `Workspace.LoadColorList<T>`. Once again, the workspace checks if the document is already open. If so, it returns the `counts` property of the opened object, else it scans the file for the field and returns it. This takes less than 10ms even for big files (1m dominoes+).

## Description of the fields in the Protobuf Definition for different object types

Every class that is serialized must have the `[ProtoContract]` decorator. For example, this is the _message_ description for an IDominoProvider:

```
1: int[] counts
2: DominoTransfer last
3: bool hasProtocolDefinition
4: byte[] source_surrogate // the bytestream of the source, saved as PNG, since we can't serialize Mat
5: IterationInformation IterationInformation
6: byte TransparencySetting
7: string ColorPath // on deserialize, the Workspace is asked for a correct reference to the color repository.
8: byte[] image_filtered_surrogate
9: DominoTransfer last_filtered
11: string colorMode_surrogate // the name of the colormode class
12: ObservableCollection<ColorFilter> color_filters
13: ObservableCollection<PreFilter> pre_filters
14: ObservableCollection<PostFilter> post_filters
100: optional: message of type FieldParameters
101: optional: message of type RectangleDominoProvider
1000: bool shapes_valid
1001: bool last_valid
1002: bool colors_valid
1003: bool image_valid
```

Some things are important to know about the [protobuf-net](https://github.com/mgravell/protobuf-net/) (de)serializer:
* Fields are (de)serialized in the order of their identifier. Therefore, the "state variables" have to come last, since their value might be changed by one of the setters of the previous fields.
* For properties to be (de)serialized it takes at least private getters and setters.
* It is possible to define a surrogate class for system types that should be serialized. If we do not want to go through this hassle, we can also define a (private) property as a surrogate that stores the information in an easier-to-serialize format, like a string or a byte array. On serialization, it is generated from the object data, and on deserialization, it is parsed into the "real" fields.
* By default, Protobuf calls the parameterless constructor (even if it is private) and then appends all serialized of a list to the initialized list (even to arrays). If the constructor does not initialize the list, a null reference exception is thrown on deserializing. This behavior can be overridden by specifying `OverwriteList = 1` on the `ProtoMember`, or by specifying `SkipConstructor=1` on the `ProtoContract`.
* If a List was empty when it was serialized, it is deserialized with `null`. So health checks after deserializing are useful - a callback after deserialization is achieved by specifying `[ProtoAfterDeserialization]` on a method.
* Inheritance is specified on the base class, not the inheriting classes, by specifing `[ProtoInclude(id, typeof(SubClass))]` on the base class. The id must be unique inside the base class, so no other fields (or subclasses) can have this ID. Inside the protocol of the base class, the choice of this id does not impose any restrictions.
* One must never change the id of a field, this breaks the format. Adding fields (and removing them) is fine.