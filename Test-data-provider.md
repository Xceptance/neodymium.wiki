We enriched the Neodymium library to have an easy way to structure and manage test data in various ways.

We support the following file types:
* *.csv
* *.xml
* *.json
* *.properties

If you have the a test data file with the same name but a different file ending. The are recognized in the order above. This means only the *.xml file would be taken into account even though a *.json file would be available.

![Test data](images/testdata.png "Test data") 

## How to use test data
Create a data map field in your test or base test class. Currently we only support the following data structure `Map<String, String>`. The field name can be of your choice. You simply need to add the `@TestData` annotation.
```Java
@TestData
public Map<String, String> data;
```
To gather data from the map you simply call `data.get("name");` Whereas "name" is the key used within the test data file.

## How to format test data
The test data files should follow a specific key value pattern. We show case the format for each type below.

### CSV
The first line of the *.csv file defines the names for the available data fields each of the following lines defines a data set. If you are writing the files by hand please pay attention that you do not add any unneeded spaces. They will lead to errors since the are added without trimming into the names or values of the data set.
```csv
name1,name2,name3
value1-set1,value2-set1,value3-set1
value1-set2,value2-set2,value3-set2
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
Test specific test data files need to have the same name as the test file and they need to be place either in the same directory as the test file or on the same path within the resource directory. The file format can be one of the above. With test specific data sets your are able to multiply the test execution. Every test method within the JUnit test will be executed once for each data set. Using this feature you can reach a higher test coverage by reusing the same code with different test data. 

Test specific data overwrites the fields from package test data.

## Package test data
You can add test data on package levels in order to structure and manage you test data that should be shared between tests. Package test data only just take the first data set into account. All other data sets are ignored.

In order to use package test data you need to add a file with the name `package_testdata` and the file ending of one of the supported types.