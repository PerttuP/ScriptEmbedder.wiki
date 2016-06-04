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


###Intantiating ScriptEmbedder
Instance of ScriptEmbedder can be created using the ScriptEmbedderBuilder class. Instantiating component requires valid configuration. Configuration consists of script entries, interpreter entries and the ScriptAPI object.

Script entries (modelled by the ScriptEntry class) contain configuration parameters for an individual script added in configuration. Attributes for ScriptEntry are listed in table below.

Script attribute|Type|Description|Valid domain
---|---|---|---|---
id|unsigned int|Unique identifier for the script.|All
scriptPath|QString|Path to the script file (relative to application's run directory.|All existing files.
scriptLanguage|QString|Language of the script.|Values matching to one of currently set interpreters.
readToRAM|bool|Determines whether the script is read to RAM memory at configuration (true) or read from disk on demand (false). Reading scripts to RAM makes execution faster but consumes extra memory.|Both
priority|unsigned int|Script priority. When using asynchronous ScriptEmbedder, scripts are prioritised based on this property. 0 is the highest priority.|All


Interpreter entries (modelled by the InterpreterEntry class) contain configuration parameters for an individual interpreter plugin. It has two attributes, which are described in the table below.

Interpreter attribute|Type|Description|Valid domain
---|---|---|---
scriptLanguage|QString|Scripting language supported by this interpreter.|All non-empty strings.
pluginPath|QString|Path to the plugin's binary file (relative to applications run directory).|All valid file identifiers ending with appropriate, system specific suffix (.dll, .so, etc.).

All entries are added to the configuration object, that will be passed to the ScripEmbedderBuilder. Configuration as a whole is considered valid if following conditions hold:
1) There is at least one interpreter entry.
2) All interpreter entries have valid attribute values.
3) All script entries have valid attribute values.
4) For each script entry, there is a suitable interpreter (languages match).
5) ScirptAPI object has been set and is not NULL.

Passing such configuration to ScriptEmbedder creates an instance of ScriptEmbedder. Note that despite valid configuration parameters, instantiation may still fail, e.g. for missing permission or non-loadable plugins. In these cases Builder returns an invalid ScriptEmbedder. ScriptEmbedder's validity can be checked calling its isValid method. In both successive and non-successive cases the ownership over the new ScriptEmbedder is passed to the user calling the Builder.

After the instance is created, user may inject a user-defined logger to receive log messages and script run reports. Note that ownership over the logger is not passed to the ScriptEmbedder instance.

Example code below illustrates setting configuration and instantiating ScriptEmbedder.
``` C++
using namespace ScriptEmbedderNS;
// Set configuration
Configuration conf;
conf.setScriptAPI( std::shared_ptr<ScriptAPI>(new MyApi()) );
conf.addInterpreter( InterpreterEntry("Python", "lib/pythonplugin.so") );
conf.addScript( ScriptEntry(0, "scripts/tinyScript.py", "Python", true, 0) );  // Read to RAM
conf.addScript( ScriptEntry(1, "scripts/hugeScript.py", "Python", false, 0) ); // Don't read to RAM
Logger* logger = new MyLogger();

// Instantiate ScriptEmbedder
ScriptEmbedder* embedder = ScriptEmbedderBuilder::createSerialEmbedder(conf);
if (!embedder.isValid()){
   std::cout << embedder.errorString() << std::endl;
   // Error handling here...
}
else {
   embedder.setLogger(logger);
   // Normal application code here...
}
```

###Other
After instantiation the ScriptEmbedder may be interacted with through the ScriptEmbedder interface. See doxygen documentation or the [header file](https://github.com/PerttuP/ScriptEmbedder/tree/master/ScriptEmbedder/include/scriptembedder.hh) for details.

Using ScriptEmbedder may require application specific plugins as interpreters. At the moment the user must provide interpreter plugin implementation. Generic plugin-generators will be added at later time. See [developer documentation](https://github.com/PerttuP/ScriptEmbedder/wiki/Developer-documentation) for information on how to create ad-hoc plugins yourself.