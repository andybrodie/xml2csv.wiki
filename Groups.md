#Groups
Groups are an important but advanced concept in xml2csv.  They allow fine over how data from multiple mappings are combined when generating output records.

It is easiest to explain the concept of groups through examples.  Note that Greedy mappings cannot have groups for reasons that will become clear.

## Groups in Action

> Note that if you want to run this for yourself, then the following command line from the cloned repo will do it:
> `java -jar xml2csv-standalone.jar -c testdata\GroupDemoConfig.xml testdata\GroupDemo.xml -o .`

Take the following input XML file:

```xml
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
```

We have a list of three people and a list of three interests.  The simplest example conversion of this uses no group specification:

```xml
<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration">
	<m:MappingList name="GroupDemo1" mappingRoot="root">
		<m:Mapping xPath="names/name" />
		<m:Mapping xPath="interests/interest"/>
	</m:MappingList>
</m:MappingConfiguration>
```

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

```xml
<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration">
	<m:MappingList name="GroupDemo2" mappingRoot="root">
		<m:Mapping xPath="names/name" group="1"/>
		<m:Mapping xPath="interests/interest" group="2"/>
	</m:MappingList>
</m:MappingConfiguration>
```

Note the use of `group="1"` and `group="2"` in the `Mapping` declarations.  This tells xml2csv to repeat the group 1 results for every single value returned by group 2.

Groups are managed in ascending order of group number.  So, if we swap the group number around, as shown below, you can see that now xml2csv will not  move to the next value matched by `names/name` until all all values of `interests/interest` have been iterated:

```xml
	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration">
		<m:MappingList name="GroupDemo3" mappingRoot="root">
			<m:Mapping xPath="names/name" group="2"/>
			<m:Mapping xPath="interests/interest" group="1"/>
		</m:MappingList>
	</m:MappingConfiguration>
```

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

```xml
<m:MappingList name="GroupDemo3" mappingRoot="root">
	<m:Mapping xPath="names/name" behaviour="Greedy" group="1" /> <!-- Group will be ignored! -->
	<m:Mapping xPath="interests/interest" group="2"/>
</m:MappingList>
```

	names_name,names_name,names_name,interests_interest
	Benjamin,William,Lincoln,Football
	Benjamin,William,Lincoln,Playing Games
	Benjamin,William,Lincoln,Cooking
	
As greedy mappings output all of their values for each record, it therefore makes no sense to assign a group number.

## Common Errors when using Groups
Setting a container and a mapping to the same group number is rarely desired and can lead to strange looking outputs.

Take the following example XML and configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<baskets>
	<basket>
		<fruit>Apple</fruit>
		<fruit>Pear</fruit>
		<fruit>Banana</fruit>
	</basket>
	<basket>
		<fruit>Strawberry</fruit>
		<fruit>Raspberry</fruit>
		<fruit>Gooseberry</fruit>
	</basket>
	<basket>
		<fruit>Kumquat</fruit>
		<fruit>Tomato</fruit>
		<fruit>Ackee</fruit>
	</basket>
</baskets>
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--Show what happens when you set contains and mappings to the same group number -->
<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<m:MappingList name="FruitBasket" group="1" mappingRoot="root/basket">
		<m:Mapping xPath="fruit" />
	</m:MappingList>
</m:MappingConfiguration>
```

> Note that we've only coerced the the group for the MappingList.  This shows how easy it is to screw up when only specifying group numbers on some elements.  What's happening here is that the `MappingList` and the `Mapping` are both using group 1.

The output of this is as follows:

	fruit
	Apple
	Raspberry
	Ackee

What's happening inside xml2csv is as follows:

1. xml2csv finds a container with three results (three baskets) and a three mapping results with three results each.
2. As they share the same group number, for each record, increment the index of the group we're processing.
3. For the first record, pull the first record from group 1 for both container and mapping.  So this is:
```xml
<basket>
	<fruit>Apple</fruit>
	<fruit>Pear</fruit>
	<fruit>Banana</fruit>
</basket>
```
4. And, pull the first field, i.e. `Apple`
5. The record is complete (as both container and mapping are Lazy), so move on to the next record and increment the group index.
6. For the second record, get the second container and second mapping.  So the basket is:
```xml
<basket>
	<fruit>Strawberry</fruit>
	<fruit>Raspberry</fruit>
	<fruit>Gooseberry</fruit>
</basket>
```
7. And the second item in this basket is `Raspberry`.
8. Repeat for the third record.

Therefore, you get the first fruit from the first basket (`Apple`), the second fruit from the second basket (`Raspberry`), and third fruit from the third basket (`Ackee`).

Whilst this might be the desired result, it usually won't be.
