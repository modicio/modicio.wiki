The test suite of modicio uses the [ScalaTest](https://www.scalatest.org/) framework. The tests are organized into integration tests, which test entire sections of modicio, and more specialized tests for Rules. There are further some utility tests that test components which are not integral to the working of the run-time modelling behavior of modicio, but provide auxiliary functions.

# Building Blocks

The tests in the test suite are built on some basic blocks, which are as follows:

## Fixtures

The test suite uses fixtures for organizing test setups. All existing fixtures share the RegistryFixture as an abstract parent class. This class implements invariant objects and setup methods for tests. Three concrete fixture classes are provided that differ in the Registry implementation that they use.

## Specs

For writing tests, then, different abstract parent classes are provided. They are derived from the different Specs ScalaTest provides (see [Specs in ScalaTest](https://www.scalatest.org/user_guide/defining_base_classes)). In particular, there is the generic Spec, which can be used for synchronous tests, and the AsyncSpec, which can be used for asynchronous tests. The AsyncSpec also provides methods for creating new instances of the fixtures. This is used in integration tests to apply tests to different Registry implementations simultaneously (see next section). Lastly, there is the FixtureSpec, which always provides a fixture when used. For easier control over which fixture is used, there are three additional derived Specs for each Registry implementation. 

## Integration Tests and Behaviors

Integration tests are special in that they are performed with all different Registry implementations. To reduce the number of individual tests that need to be written, behaviors are introduced and then applied to all different fixtures (see [Behaviors in ScalaTest](https://www.scalatest.org/user_guide/sharing_tests)). Here, the intended behaviors are written as traits, which are then used by the actual test classes.