# Saving Documents and File Structure

## Workspace
When opening a document, no matter if Field, Color Repository or Master Plan, you have to ask the `Workspace` to open the object. The workspace keeps track of all opened files, for faster access and validity checks.

The Workspace itself is just a `List<Tuple<string, IWorkspaceLoadable>>` of references of opened files and their absolute path.

Opening files is possible with their absolute path and their relative path, relative to the `root_path` of the Workspace.

## Different Types of Documents and their opening mechanisms
All files that should be registered in the Workspace have to implement the interface `IWorkspaceLoadable`. The interface is actually empty, it just serves as a wrapper for all egligible document types. Those documents are opened by calling the generic static method `Workspace.Load<T>`. If the document is already opened, the reference to the object is returned, else the document is opened and added to the Workspace. 
An interesting property of the serializer is the following: Even with inherited objects, it understands the exact type and uses its appropriate (de)serializer. So calling `Workspace.Load<IDominoProvider>()` for a `FieldDocument` file, you will get a `FieldDocument` object.

**Important notice:** Nothing is removed from the workspace automatically. This may lead to memory leaks if tabs are not properly closed.

Object file types have a property `counts[]` that can be accessed without loading the entire file, thanks to ProtoBufs properties. In order to allow this, the document must implement `IWorkspaceColorListLoadable`. Then, you can load the color list by calling `Workspace.LoadColorList<T>`. Once again, the workspace checks if the document is already open. If so, it returns the `counts` property of the opened object, else it scans the file for the field and returns it. This takes less than 10ms even for big files (1m dominoes+).

## Description of the fields in the Protobuf Definition for different object types

Every class that is serialized must have the `[ProtoContract]` decorator. For example, this is the _message_ description for an IDominoProvider:

1. a
5. b