#Implementation details

This page provides information about internal implementation of the ScriptEmbedder component. This page is directed to developers maintaining or improving the component.

##Internal structure
The class diagram for the ScriptEmbedder component is shown below.
![](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/doc/ScriptEmbedderClassDiagram.jpg)

Classes and interfaces in the public interface are described in user manual. Here is a short description of remaining classes that are invisible to users.

**InterpreterLoader:** This class is responsible for loading plugins for ScriptEmbedder. This class is rather trivial, since it basically encapsulates the QPluginLoader class from the QtCore library. However, having this class is reasonable for easier testability and reusage in future implementations for ScriptEmbedder interface. The InterpreterLoader has unit tests defined in the Tests/InterpreterLoaderTest directory.

**SerialScriptEmbedder:** This class is so far the only implementation for the ScriptEmbedder interface. It implements the interface without creating new threads to run scripts asynchronously. This class can be instantiated calling ScriptEmbedderBuilder's createSerialEmbedder method. This class has unit tests defined in Tests/SerialScriptEmbedderTest directory.

