#Groups
Groups are an important but advanced concept in xml2csv.  They allow fine over how data from multiple mappings are combined when generating output records.

It is easiest to explain the concept of groups through examples.  Note that Greedy mappings cannot have groups for reasons that will become clear.

## Groups in Action

> Note that if you want to run this for yourself, then the following command line from the cloned repo will do it:
> `java -jar xml2csv-standalone.jar -c testdata\GroupDemoConfig.xml -i testdata\GroupDemo.xml -o .`

Take the following input XML file:

	<?xml version="1.0" encoding="UTF-8"?>
	<root>
		<names>
			<name>Benjamin</name>
			<name>William</name>
			<name>Lincoln</name>
		</names>
		<interests>
			<interest>Football</interest>
			<interest>Playing Games</interest>
			<interest>Cooking</interest>
		</interests>
	</root>
	
We have a list of three people and a list of three interests.  The simplest example conversion of this uses no group specification:

	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration">
		<m:MappingList name="GroupDemo1" mappingRoot="root">
			<m:Mapping xPath="names/name" />
			<m:Mapping xPath="interests/interest"/>
		</m:MappingList>
	</m:MappingConfiguration>

When executed, xml2csv  matches the first name with the first interest, the second name with the second interest, and the third name with the third interest, like this:
		
	names_name,interests_interest
	Benjamin,Football
	William,Playing Games
	Lincoln,Cooking

However, what if the semantics of the message meant that all three interests were associated with each person, as follows?

	names_name,interests_interest
	Benjamin,Football
	William,Football
	Lincoln,Football
	Benjamin,Playing Games
	William,Playing Games
	Lincoln,Playing Games
	Benjamin,Cooking
	William,Cooking
	Lincoln,Cooking

This is where we need groups.  When defined, each group has a natural number associated with it.  Mappings that share the same group number are incremented together when iterating over data to create output records.

The above output was generated using the following configuration:

	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration">
		<m:MappingList name="GroupDemo2" mappingRoot="root">
			<m:Mapping xPath="names/name" group="1"/>
			<m:Mapping xPath="interests/interest" group="2"/>
		</m:MappingList>
	</m:MappingConfiguration>

Note the use of `group="1"` and `group="2"` in the `Mapping` declarations.  This tells xml2csv to repeat the group 1 results for every single value returned by group 2.

Groups are managed in ascending order of group number.  So, if we swap the group number around, as shown below, you can see that now xml2csv will not  move to the next value matched by `names/name` until all all values of `interests/interest` have been iterated:

	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration">
		<m:MappingList name="GroupDemo3" mappingRoot="root">
			<m:Mapping xPath="names/name" group="2"/>
			<m:Mapping xPath="interests/interest" group="1"/>
		</m:MappingList>
	</m:MappingConfiguration>

	names_name,interests_interest
	Benjamin,Football
	Benjamin,Playing Games
	Benjamin,Cooking
	William,Football
	William,Playing Games
	William,Cooking
	Lincoln,Football
	Lincoln,Playing Games

## Automatically Allocated Groups

To provide sensible default behaviour for groups (i.e. when they're _not_ specified) it's important
to understand exactly what that behaviour is, so that you don't get any nasty surprises when using groups.

The following is the algorithm for allocating a group number to a mapping:

1. If a group number is specified for a greedy mapping, group number is forced to -1.  This cannot be overridden (any value provided for group will be ignored), nor can any non-greedy group use -1.  __All__ specified group numbers are >=0.
2. If a group number is specified for a lazy mapping, then use that group number.
3. If a group number is not specified then use the group number of the parent container.

The following is the algorithm for allocating a group number to a parent container:

1. Start with group number 0.
2. Each time a new container is found in the configuration, increment group number.
	
## Greedy Mappings and Groups

As stated at the top of this document, greedy groups cannot have group numbers.  If a group number is specified for a greedy mapping then it will be ignored:

	<m:MappingList name="GroupDemo3" mappingRoot="root">
		<m:Mapping xPath="names/name" behaviour="Greedy" group="1" /> <!-- Group will be ignored! -->
		<m:Mapping xPath="interests/interest" group="2"/>
	</m:MappingList>

	names_name,names_name,names_name,interests_interest
	Benjamin,William,Lincoln,Football
	Benjamin,William,Lincoln,Playing Games
	Benjamin,William,Lincoln,Cooking
	
As greedy mappings output all of their values for each record, it therefore makes no sense to assign a group number.

## Common Errors when using Groups
Setting a container and a group number to th