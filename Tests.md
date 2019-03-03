# Unit tests
## Technologies
Mockito
## When to write ?
The unit tests allow to test a method, especially services method.
So, we mock the others parts, classes or components which the method tested interact with. Mockito is used for that.


# Integration tests
## Technologies
WebTestClient from Spring Test Web Reactive
## When to write ?
The integration tests allow to test a part, a functionality of the application.
So we test a set of methods that will interact.
The webclient allow to performing web requests.
So for each feature, we have to create integration tests.

# Acceptance tests
## Technologies
Cucumber
## When to write ?
The acceptance tests allow to test scenario, a use case.
The difference with the integration test, is that the integration test is used to test a functionnality, the interaction between methods, parts, components of the application. Whereas the acceptance test is focused on steps of a scenario which can use many parts of the application.

