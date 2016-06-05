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

**constructorAndIsValidTest:** Tests the parametrized Configuration constructor, and Configuration's isValid method. Implemented as a data driven test. Test data is defined in the constructorAndIsValidTest_data function right below. This test case requires some actual script files. Script files are located in the testfiles-directory.

**apiSetterGetterTest:** Tests Configuration setter and getter methods for the API object.

**interpreterTest:** Tests methods related to managing  interpreter settings. The tested methods are Configuration's addInterpreter-, removeInterpreter-, getInterpreter-, interpreters- and hasInterpreter-method.

**scriptTest:** Tests methods related to managing script settings. The tested methods are Configuration's addScript-, removeScript-, getScript-, scripts- and hasScript-method.