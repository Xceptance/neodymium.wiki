We enriched the Neodymium library to have an easy way to structure and manage test data in various ways.

We support the following file types:
* *.csv
* *.xml
* *.json

## How to format test data
The test data files should follow a specific key value pattern. We show case the format for each type below.

### CSV
```csv
name1, name2, name3
value1-set1, value2-set1, value3-set1
value1-set2, value2-set2, value3-set2
```

### XML
Our XML format has a `datafile` root element. This can hold as `dataset` element which results in a execution of the test method using the `data` elements as available parameters for that execution.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<datafile>
	<dataset>
		<data key="name1">value1-set1</data>
		<data key="name2">value2-set1</data>
		<data key="name3">value3-set1</data>
	</dataset>
	<dataset>
		<data key="name1">value1-set2</data>
		<data key="name2">value2-set2</data>
		<data key="name3">value3-set2</data>
	</dataset>
</datafile>
```

### JSON
Our JSON format represents an array of objects. Each JSON object results in a execution of the test method using the data it holds.
```js
[
{"name1":"value1-set1", "name2":"value2-set1", "name3":"value3-set1"},
{"name1":"value1-set2", "name2":"value2-set2", "name3":"value3-set2"}
]
```
## Test specific data sets


## Package test data
You can add test data on package levels in order to structure and manage you test data that should be shared between tests.

In order to use package test data you need to add a file with the name `package_testdata` and the file ending of one of the supported types.




