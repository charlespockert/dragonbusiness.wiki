### Messages.conf
Contains message templates for messages sent to Player/Console etc

Example:

```
messages {
	# GLOBALS
	
	# padding character for paginated headers/footers
	padding: "=",
	
	# /c list - paginated company listing
	list: {
		list_heading: "Company List"
		list_item: "<data.name> - CEO: <data.id> - Total Employees: <data.numberOfEmployees> - Total Worth: <data.id>"
	}
}
```

The messages use the [StringTemplate](http://www.stringtemplate.org/) library which has a wealth of formatting features, but we will only use the following:

```
// dotted notation to retrieve a property - "data" will always represent the subject of the template
<data.property>

// colour notation to format the next piece of text as a colour
<colors.RED>

// Example
"<colors.RED>Some red text <colors.WHITE>and some white text"
```

### Sql.conf
Settings for the backing database including the database name, username and pass