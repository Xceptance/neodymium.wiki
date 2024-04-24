### Basic Information

The `KeepBrowserOpen(onFailure)` annotation is used to decide whether the browser should be closed or not after the test fails and is an addition to the configuration properties `keepBrowserOpen` and `keepBrowserOpenOnFailure`. Both, test methods and test classes can be annotated and the annotation's default value is `false`.

### Examples

1. If `keepBrowserOpen = true` and `keepBrowserOpenOnFailure = true`:
	* If the test fails, the browser stays open
	* If the test doesn't fail, the browser stays open

2. If `keepBrowserOpen = true/false` and `keepBrowserOpenOnFailure = true`:
	1. The test class or method is annotated with `KeepBrowserOpen(onFailure="true")`:
		* If the test fails, the browser stays open
		* If the test doesn't fail, the browser closes

	2. The test class or method is annotated with `KeepBrowserOpen(onFailure="false")`:
		* If the test fails, the browser stays open
		* If the test doesn't fail, the browser stays open

3. If `keepBrowserOpen = true/false` and `keepBrowserOpenOnFailure = false`:
	1. The test class or method (not both) is annotated with `KeepBrowserOpen(onFailure="true")`:
		* If the test fails, the browser stays open
		* If the test doesn't fail, the browser closes

	2. The test class or method (not both) is annotated with `KeepBrowserOpen(onFailure="false")`:
		* If the test fails, the browser stays open
		* If the test doesn't fail, the browser stays open

4. If `keepBrowserOpen = false` and `keepBrowserOpenOnFailure = false` and the test class is annotated with `KeepBrowserOpen(onFailure="true")`:
	* The test method is annotated with `KeepBrowserOpen(onFailure="false")`:
	* If the test fails, the browser stays open
	* If the test doesn't fail, the browser stays open

**NOTE**: The `keepBrowserOpen` and `keepBrowserOpenOnFailure` property is set in the `config/test.properties` file.