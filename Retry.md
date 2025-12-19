# Retry flacky tests

Flaky tests, caused by minor test or application issues, can be a major drain on productivity and undermine the general perception of the test reports. To stabilize such tests, we added the `@Retry` annotation, allowing the test automation to retry a specific test on specific error messages.

## Number of retries
It is possible to simply retry tests on any error with plain `@Retry`. In this case the test will be retired twice after the original failure. You can also adjust the number of retries by setting them explicitly `@Retry(maxNumberOfRetries = 4)`

## Retry only on specific error message

To avoid hiding flaky issues with retires on failures, it often makes sense to specify what on what errors the test should be retired. You can do so by mentioning  `@Retry(maxNumberOfRetries = 4, exceptions = { "HERE" })` text that is contain on such error messages in the `exceptions` parameter list.

As the annotation is overridable it's sufficient to added to e.g. common abstract test class that is common for all flaky tests of the type. The list of acceptable exceptions can always be extended by child classes, meaning, deciding whether the test should be retried, the  `exceptions` parameter of the current test class will be considered along with the parameters of the parent classes

