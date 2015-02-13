# Greedy Mappings

All containers and mappings can be configured as `Lazy` or `Greedy`.  By default, all mappings are `Lazy`.

When a lazy mapping encounters multiple results as a result of executing its `mappingRoot` (containers) or `valueXPath` (mapping) XPath expressions, it will output one result per record.

Conversely, when a `Greedy` mapping encounters multiple results, it outputs them all in the same record one after another.

This means that the number of fields in a record is dependent on the data in the XML files to be converted.

## Simple Example

Let's use the following XML example file:


## Complex Example

A more complex example can be found in `HeavilyNestedInstance.xml`, and its corresponding `HeavingNestedInlineConfig.xml` input file.

	<?xml version="1.0" encoding="UTF-8"?>
	<Level1 data="L1_1">
		<Level2 data="L2_1_1">
			<Level3 data="L3_1_1">
				<Level4 data="L4_1_1_1_1" />
				<Level4 data="L4_1_1_1_2" />
			</Level3>
			<Level3 data="L3_1_1_2">
				<Level4 data="L4_1_1_2_1" />
				<Level4 data="L4_1_1_2_2" />
				<Level4 data="L4_1_1_2_3" />
				<Level4 data="L4_1_1_2_4" />
				<Level4 data="L4_1_1_2_5" />
				<Level4 data="L4_1_1_2_6" />
			</Level3>
		</Level2>
		<Level2 data="L2_1_2">
			<Level3 data="L3_1_2_1">
				<Level4 data="L4_1_2_1_1" />
				<Level4 data="L4_1_2_1_2" />
			</Level3>
			<Level3 data="L3_1_2_2">
				<Level4 data="L4_1_2_2_1" />
				<Level4 data="L4_1_2_2_2" />
				<Level4 data="L4_1_2_2_3" />
			</Level3>
			<Level3 data="L3_1_2_3"/>
		</Level2>
		<Level2 data="L2_1_3"/>
		<Level2 data="L2_1_4"/>
	</Level1>

For clarity, this document has 4 levels of hierarchy.  The top level is `Level1`, then children of that are `Level2`, then `Level3` and `Level4`.  The configuration file we're going to use with this is as follows:

	<?xml version="1.0" encoding="UTF-8"?>
	<!-- Output every Level2 element's data in a single row, i.e. inline levels 3 and 4 -->
	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<m:MappingList name="HeavilyNestedInstance" mappingRoot="/Level1/Level2">
			<m:Mapping name="Level1" xPath="../@data" behaviour="Lazy" group="1" />
			<m:Mapping name="Level2" xPath="@data" behaviour="Lazy" group="1" />
			<m:MappingList name="Level3List" mappingRoot="Level3" behaviour="Greedy">
				<m:Mapping name="Level3" xPath="@data" behaviour="Greedy" group="2" nameFormat="WithParentCount" />
				<m:Mapping name="Level4" xPath="Level4/@data" behaviour="Greedy" group="2" nameFormat="Custom" customNameFormat="%1$s_%4$d_%2$d" />
			</m:MappingList>
		</m:MappingList>
	</m:MappingConfiguration>
	
This mapping configuration instructs xml2csv to put all the values of `Level1` and `Level2` in pairs on separate records.  However, all the `Level3` and `Level4` values should be flattened in to a single record.

This is the output:

	Level1,Level2,Level3_1,Level4_1_1,Level4_1_2,Level4_1_3,Level4_1_4,Level4_1_5,Level4_1_6,Level3_2,Level4_2_1,Level4_2_2,Level4_2_3,Level4_2_4,Level4_2_5,Level4_2_6,Level3_3,Level4_3_1,Level4_3_2,Level4_3_3,Level4_3_4,Level4_3_5,Level4_3_6
	L1_1,L2_1_1,L3_1_1,L4_1_1_1_1,L4_1_1_1_2,,,,,L3_1_1_2,L4_1_1_2_1,L4_1_1_2_2,L4_1_1_2_3,L4_1_1_2_4,L4_1_1_2_5,L4_1_1_2_6,,,,,,,
	L1_1,L2_1_2,L3_1_2_1,L4_1_2_1_1,L4_1_2_1_2,,,,,L3_1_2_2,L4_1_2_2_1,L4_1_2_2_2,L4_1_2_2_3,,,,L3_1_2_3,,,,,,
	L1_1,L2_1_3,,,,,,,,,,,,,,,,,,,,,
	L1_1,L2_1_4,,,,,,,,,,,,,,,,,,,,,

This is pretty complicated.  The best way to read it is slowly and field at a time.  Each value and level is labelled so you can see the entire hierarchy and map from the XML to the CSV file easily.

Notice how xml2csv keeps the number of fields in each record consistent.  I.e. the first record has 6 empty fields on it.  This is because the second record has 3 `Level3` elements.  Because the largest number 
of `Level4` elements beneath a single `Level3` element is 6, _all_ `Level3` elements must take 6 children.

Because xml2csv needs to be scalable to support as many documents input documents as required, it can't know until it's parsed the final document the maximum number of fields available, unless forced by `minOccurs` and `maxOccurs` (see [[Tutorial]]).  It handles this using _Intermediate Mode_.

## Intermediate Mode

Intermediate mode is used for pivot mappings ([[Pivot]]) and greedy mappings (see above).  Where the number of fields in a record is controlled by the data within the XML documents being converted.

Intermediate mode causes all the results of mapping execution to be dumped to a `CSI` file (CSV Intermediate file).  Once all the documents are parsed, the CSI file is converted to a CSV file.

The implementation of the CSI file is actually just a dump of the results using standard Java serialization which has been zipped.

Using Intermediate mode should be avoided if possible because of the performance penalty of going via an intermediate format.  Pivot mappings, by their definition, cannot avoid this.  However, greedy mappings can use the `minOccurs` and `maxOccurs` values.  If these are set to the _same, non-zero number_ then the number of fields output by that mapping is _fixed_, so the usual direct mode (writing straight to CSV) can be used.