#User manual

This wiki page contains all necessary information for compiling and using the ScriptEmbedder component in your own projects. This page describes the component in its current form, and will be updated as more features are implemented. The ScriptEmbedder consists of the component itself and its plugins. This manual focuses on the component itself. Plugins are user application specific, and therefore no existing plugins are provided. See developer documentation for instructions on how to implement your own plugins. There may be language-specific plugin source code generators available at later time. Instructions on how to use such generators are added on this page when generators are implemented.

##Compilation and deployment
ScriptEmbedder source code comes with Qt project file required to compile the code using QMake. Compiling the code and using the component requires Qt's core module and a compiler supporting C++11 standard. Once the code is compiled there should be a shared library called 'ScriptEmbedder' in the project's build path. You may move the library file to location of your choice.

To use the component in your own application, link the library file as a shared library with your application. You also need to add the ScriptEmbedder's include-diretory to your compiler's include path. You may copy the include-directory to location of your choice. After this, classes and interfaces defined in the include directory are availabe to your application code.

##Using the component
This section describes how to use the ScriptEmbedder component in other applications.

###Classes and interfaces
Classes and interfaces available to the component user are defined in the include directory. Classes and interfaces are documented using Doxygen, and user may generate html-documentation for those running doxygen in ScriptEmbedder project root directory. Here is a short description of each available class and interface. All classes and interfaces are defined under the 'ScriptEmbedderNS' namespace.

**The ScriptEmbedder interface:** This interface is used to interact with the component once it has been instantiated. It defines methods to run scripts, add scripts and interpreters, remove scripts, set new configuration and receive log messages and reports on executed scripts.

**The Logger interface:** Component user may provide implementation for this interface. Implementing the interface and injecting it to ScriptEmbedder using the ScriptEmbedder interface enables log messages and script run reports.

**The ScriptEmbedderBuilder class:** Use this class to instantiate the component. The class will create a ScriptEmbedder instance of type determined by the used instantiation method and configuration.

**The Configuration class:** Container for ScriptEmbedder configuration parameters. Configuration consists of list of predefined scripts and their configuration parameters (ScriptEntry), list of available interpreters and their configuration parameters (InterpreterEntry), and the ScriptAPI object provided to the interpreters. See section 'Intantiating ScriptEmbedder' for further information.

**The ScriptAPI class:** This class is the empty base class for user-defined interface provided to the script interpreters. Inherit your custom ScriptAPI from this class. If there is no need for such call-back interface, use instance of this empty class as your api object in configuration (see section 'Instantiating ScriptEmbedder').

**The InterpreterPlugin interface:** This interface is the base class for all interpreter plugins. This is usefull only for developers creating plugins. Component user may not need to refer to this interface at all. See developer documentation for instructions on how to create interpreter plugins.

**The ScriptInterpreter interface:** This is the base class for the actual script interpreters instantiated by interpreter plugins. ScriptEmbedder communicates with the interpreters, and component user may never need to refer to this interface. See developer documentation for instructions on how to create interpreters and interpreter plugins.