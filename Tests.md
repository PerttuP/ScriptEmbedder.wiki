#Tests
This page describes the automated tests. This documentation is directed to developers evaluating test coverage, debugging found errors and creating more tests.

All automated tests are implemented with the QTest framework. All automated tests are located in the Tests directory, each Test in its own subproject. Said subprojects contain necessary test data and stub implementations needed for testing. There are currently three test projects: ConfigurationTest, InterpreterLoaderTest and SerialScriptEmbedderTest. Each test project is described in detail in following sections.

##The ConfigurationTest project
This test project implements unit tests for the Configuration, ScriptEntry and InterpreterEntry classes, all defined in [configuration.hh](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/include/configuration.hh) and implemented in [configuration.cc](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/src/configuration.cc) in the ScriptEmbedder project. Test cases are defined in [tst_configurationtest.cc](https://github.com/PerttuP/ScriptEmbedder/blob/master/Tests/ConfigurationTest/tst_configurationtest.cc) in the ConfigurationTest project. Tests consist of following test cases:

**scriptEntryConstructorTest:** This test case tests both ScriptEntry class constructors (default and parametrized).

**interpreterEntryConstructorTest:** This test case tests both ScriptEntry class constructors (default and parametrized).

**interpreterComparisonTest:** Tests the InterpreterEntry class equality comparison (operator==). Implemented as a data driven test. Test data is defined in the interpreterComparisonTest_data function right below.

**scriptComparisonTest:** Tests the ScriptEntry class equality comparison (operator==). Implemented as a data driven test. Test data is defined in the scriptComparisonTest_data function right below.

**defaultConstructorTest:** Tests the Configuration class default constructor.

**constructorAndIsValidTest:** Tests the parametrized Configuration constructor, and Configuration's isValid method. Implemented as a data driven test. Test data is defined in the constructorAndIsValidTest_data function right below. This test case requires some actual script files. Script files are located in the testfiles-directory. These test files are all actually empty, since file contets do not matter in Configuration's validity checks.

**apiSetterGetterTest:** Tests Configuration setter and getter methods for the API object.

**interpreterTest:** Tests methods related to managing  interpreter settings. The tested methods are Configuration's addInterpreter-, removeInterpreter-, getInterpreter-, interpreters- and hasInterpreter-method.

**scriptTest:** Tests methods related to managing script settings. The tested methods are Configuration's addScript-, removeScript-, getScript-, scripts- and hasScript-method.

##InterpreterLoaderTests
This test project implements unit tests for the InterpreterLoader class, defined in [interpreterloader.hh](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/src/interpreterloader.hh) and implemented in [interpreterloader.cc](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/src/interpreterloader.cc) in ScriptEmbedder project. The InterpreterLoader class is part of ScriptEmbedder's internal implementation, and not directly visible to the user. The test project actually consists of three subproject described below.

**InterpreterLoaderTest:** This is the actual test project, containing test cases for the InterpreterLoader class. Test cases are located in the [tst_interpreterloadertests.cc](https://github.com/PerttuP/ScriptEmbedder/blob/master/Tests/InterpreterLoaderTest/InterpreterLoaderTest/tst_interpreterloadertest.cc) file.

**InterpreterPluginStub:** This project implements an interpreter plugin that is used to test loading plugins. The plugin is a stub, and cannot be used as an interpreter for any language with the ScriptEmbedder component. It is sufficient for testing the InterpreterLoader though.

**DifferentPlugin:** This project implements a plugin that is not a subtype of InterpreterPlugin interface. This plugin is used for testing InterpreterLoader with plugin of an invalid type.


Unit test in the InterpreterLoaderTest project consist of following test cases:

**interpreterLoaderSuccess:** This test case tests using the InterpreterLoader in a positive use case. Test case loads and unloads the IterpreterPluginStub plugin.

**interpreterLoaderFailure:** This test case tests using the InterpreterLoader in negative use cases. It tries to load plugins in different erroneus cases, such as an invalid plugin path, a wrong kind of plugin and plugin for a wrong language. Test case is implemented as a data driven test. Test data is defined in the interpreterLoaderFailure_data function right below the test case.

##SerialScriptEmbedderTest
This test project implements unit tests for the SerialScriptEmbedder class defined in [serialscriptembedder.hh](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/src/serialscriptembedder.hh) and implemented in [serialscriptembedder.cc](https://github.com/PerttuP/ScriptEmbedder/blob/master/ScriptEmbedder/src/serialscriptembedder.cc) in the ScriptEmbedder project. The SerialScriptEmbedder class is one implementation for the ScriptEmbedder interface. SerialScriptEmbedder does not create new threads, and executes scripts before returning from the execute-method. This class is not directly visible for the user.

The test project consists of two subproject:

**InterpreterTestPlugin:** This project implements an interpreter plugin and an interpreter stub used for testing purposes. This plugin is a stub implementation and cannot be used as an actual interpreter with ScriptEmbedder component.

**SerialScriptEmbedderTest:** The actual test project containing test cases for the SerialScriptEmbedder class. Test cases are defined in the [tst_serialscriptembeddertest.cc](https://github.com/PerttuP/ScriptEmbedder/blob/master/Tests/SerialScriptEmbedderTest/SerialScriptEmbedderTest/tst_serialscriptembeddertest.cc) file. Tests consist of following test cases:


**constructorTest:** Tests the SerialScriptEmbedder constructor in both successive and non-successive cases. Test case is implemented as a data driven test. Test data is defined in the constructorTest_data function right below the test case.

**destructorTest:** Makes sure that SerialScriptEmbedder destructor unloads used plugin. Test case is implemented as data driven test. It reuses test data from constructorTest.

**resetTest:** Tests the SerialScriptEmbedder reset method in both successive and non-successive cases. Test case is implemented as a data driven test. Test data is defined in the resetTest_data function right below the test case.

**addScriptTest:** Tests adding scripts to current configuration using the SerialScriptEmbedder addScript method. Both positive and negative test cases are included. Test case is implemented as a data driven test. Test data is defined in the addScriptTest_data function right below the test case.

**removeScriptTest:** Tests removing scripts from current configuration using the SerialScriptEmbedder removeScript method. Both positive and negative test cases are included.

**addInterpreterTest:** Tests adding interpreters to current configuration using the SerialScriptEmbedder addInterpreter method. Both positive and negative test cases are included. Test case is implemented as a data driven test. Test data is defined in the addInterpreterTest_data function right below the test case.

**runScriptTest:** Tests executing scripts using the SerialScriptEmbedder execute method. Both positive and negative test cases are included. Test case is implemented as a data driven test. Test data is defined in the runScriptTest_data function right below the test case.