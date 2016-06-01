#User manual

This wiki page contains all necessary information for compiling and using the ScriptEmbedder component in your own projects. This page describes the component in its current form, and will be updated as more features are implemented. The ScriptEmbedder consists of the component itself and its plugins. This manual focuses on the component itself. Plugins are user application specific, and therefore no existing plugins are provided. See developer documentation for instructions on how to implement your own plugins. There may be language-specific plugin source code generators available at later time. Instructions on how to use such generators are added on this page when generators are implemented.

##Compilation and deployment
ScriptEmbedder source code comes with Qt project file required to compile the code using QMake. Compiling the code and using the component requires Qt's core module and a compiler supporting C++11 standard. Once the code is compiled there should be a shared library called 'ScriptEmbedder' in the project's build path. You may move the library file to location of your choice.

To use the component in your own application, link the library file as a shared library with your application. You also need to add the ScriptEmbedder's include-diretory to your compiler's include path. You may copy the include-directory to location of your choice. After this, classes and interfaces defined in the include directory are availabe to your application code.
