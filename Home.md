Welcome to the ScriptEmbedder wiki! This wiki document describes the ScriptEmbedder component and its plugins in both user and developer perspectives.

#General description and purpose
The ScriptEmbedder component is a reusable, application domain independent component which is used to embed scripting languages into C++ applications. This component is a generalization for the SignalHandler application used in the [Auxilo2 smart home project](http://github.com/coder4803/auxilo2). Embedding scripting languages into C++ application increases application's run-time flexibility: Application logic can be modified simply editing script files, with no need to re-compile C++ code. Changes can be applied even at run time.

Component allows C++ application to run scripts in various different languages. Scripting language support is implemented as plugins, enabling use of any wide-spread or user-defined scripting language. Support for different scripting languages can be used simultaniously. Component also allows injecting an user-defined call-back interface to the script interpreter plugins, thus allowing executed scripts to interact with the host C++ application.

#User manual
Follow the link below to view the user manual page. The user manual page contains all vital information required to compile and use the ScriptEmbedder component without delving into implementation details.

[User maunual](https://github.com/PerttuP/ScriptEmbedder/wiki/User-manual)

#Developer documentation

Follow the link below to view the developer documentation wiki page. The developer documentation describes component architecture and implementation details useful for further development and maintenance.

[Developer documentation] (https://github.com/PerttuP/ScriptEmbedder/wiki/Developer-documentation)
