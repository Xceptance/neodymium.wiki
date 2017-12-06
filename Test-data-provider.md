We enriched the Neodymium library to have an easy way to structure and manage test data in various ways.

We support the following file types:
* *.csv
* *.xml
* *.json

## Package test data
You can add test data on package levels in order to structure and manage you test data that should be shared between tests.

In order to use package test data 

## Test specific data sets


## How to format test data

### CSV
```csv
name1, name2, name3
value1-set1, value2-set1, value3-set1
value1-set2, value2-set2, value3-set2
```

### XML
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
```json
[
{"name1":"value1-set1", "name2":"value2-set1", "name3":"value3-set1"},
{"name1":"value1-set2", "name2":"value2-set2", "name3":"value3-set2"}
]
```



