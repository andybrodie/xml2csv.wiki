#Pivot Mappings

Pivot mappings are very useful when the desired structure of the CSV file is dependant on the structure or values contained within the input XML.

For example, take the following XML document:

	<?xml version="1.0" encoding="UTF-8"?>
	<family>
		<record>
			<field name="name" value="Tom" />
			<field name="age" value="32" />
			<field name="address" value="Home" />
		</record>
		<record>
			<field name="title" value="Dr" />
			<field name="address" value="Home" />
			<field name="age" value="20" />
			<field name="name" value="Dick" />
		</record>
		<record>
			<field name="name" value="Harry" />
			<field name="age" value="44" />
			<field name="address" value="Away" />
			<field name="title" value="Mr" />
		</record>
		<record>
			<field name="age" value="10" />
			<field name="suffix" value="Jr" />
			<field name="name" value="John" />
		</record>
	</family>
	
Here we can see that the XML file contains descriptions of people.  What we could do is define the following mapping to extract this data, based on the knowledge that the attributes in use are `name`, `age`, `address`, `title`, `suffix`:
	
	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<m:MappingList name="SimplePivotOutput" mappingRoot="family/record">
			<m:Mapping name="name" xPath="field[@name='name']/@value" />
			<m:Mapping name="age" xPath="field[@name='age']/@value" />
			<m:Mapping name="address" xPath="field[@name='address']/@value" />
			<m:Mapping name="title" xPath="field[@name='title']/@value" />
			<m:Mapping name="suffix" xPath="field[@name='suffix']/@value" />
		</m:MappingList>
	</m:MappingConfiguration>
	
It's clear that there are two major problems with this configuration:

1. Readability is poor.  Each mapping has an XPath statement that's now a query rather than just a straight path to an element.
2. If another field type (i.e. a new value for `family/record/field/@name`) is added to the XML at a later date then a new `Mapping` must be added to the configuration file.  If your input file has hundreds of potential fields, this is a major overhead and likely to fall foul of manual errors.

_However_, it does work:

	name,age,address,title,suffix
	Tom,32,Home,,
	Dick,20,Home,Dr,
	Harry,44,Away,Mr,
	John,10,,,Jr

Pivot mappings overcome both of these problems.  Here is a configuration file that outputs exactly the same outputs _and_ will cope with any new fields added at a later date:

	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<m:PivotMapping name="SimplePivotOutput"
						mappingRoot="family/record"
						kvPairRoot="field"
						keyXPath="@name"
						valueXPath="@value" />
	</m:MappingConfiguration>
	
Because `PivotMapping`s are effectively containers, they can exist as top-level elements of the configuration.

The meaning of each parameter is as follows:

|Parameter|Mandatory|Description|
|---------|---------|-----------|
|`mappingRoot`|N|An XPath expression that will return the roots to find key/value pairs within.  If omitted the current node (or document root node) will be used.|
|`kvPairRoot`|Y|An XPath expression from which the `keyXPath` and `valueXPath` expressions will be evaluated.  This will be executed relative to mapping roots.|
|`keyXPath`|Y|An XPath expression, executed against `kvPairRoot` results which returns the field names.|
|`valueXPath`|Y|An XPath expression, executed against `kvPairRoot` results which returns the values for a particular field.|

In addition, `PivotMapping`s support all the other container attributes: `group`, `behaviour`, `name`, `minOccurs`, `maxOccurs`, `nameFormat` and `customNameFormat`, see [[Tutorial]] for more information.

Technical note: All `PivotMapping` instances cause xml2csv to execute in _intermediate output_ mode, see [[Greedy]] for more information.
