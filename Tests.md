#Tests
This page describes the automated tests. This documentation is directed to developers evaluating test coverage, debugging found errors and creating more tests.

All automated tests are implemented with the QTest framework. All automated tests are located in the Tests directory, each Test in its own subproject. Said subprojects contain necessary test data and stub implementations needed for testing. There are currently three test projects: ConfigurationTest, InterpreterLoaderTest and SerialScriptEmbedderTest. Each test project is described in detail in following sections.

