#Tutorial
This page, and the various pages linked from it, provided a tutorial that will allow you to get started with xml2csv and understand how to configure it to do what you want.

## Downloading xml2csv
xml2csv releases are available from this site. You [download the latest release](https://github.com/andybrodie/xml2csv/releases/latest) or clone to your own machine and build.

To build xml2csv, you will need:
	
1. [Oracle Java](https://java.com/en/download/), version 1.6 or later.
2. [Apache Ant](http://ant.apache.org/), suggested version 1.9.4, but 1.6 onwards should be ok.
2. [Apache Ivy](http://ant.apache.org/ivy/), suggested version 2.4.0.

All other dependencies are downloaded by Ivy.

To build xml2csv, run ant in the root directory of the cloned project.  The default target, `build`, will download all the dependencies using Ivy then compile the source code to a `bin` directory.

If you want to build the standalone jar, then use `ant build-standalone-jar`.  To run the unit tests and get a junit report, run `ant junit-report`.

## How xml2csv works
Running xml2csv requires three things: a configuration file(s), a set of input XML files, and an output directory to write CSV files to.  You only need to specify a configuration file.  The current working directory will be used as both the input and the output directory if not specified.

The input files are specified as a list of file names or directory names.  If a file name is specified that that file will be added to a list of files to convert.If a directory is specified then all XML files within that directory, or any subdirectory, will be converted.  Note that you can specify filters to select only XML files that match specific criteria when you learn about configuration files.  

The output directory is where all the output CSV files are written.  By default, each time you run xml2csv any existing output files are overwritten.  An option (`-a`) will instruct xml2csv to append to existing files where they exist.

The configuration file explains to xml2csv how to convert each input XML to a CSV file.  Because XML files are hierarchial and contain one-to-many parent/child relationships, it is not necessarily straightforward to create a flat CSV file.  The configuration file allows the user to specify how to navigate an XML document to map to each output CSV field.

## Running xml2csv
Running xml2csv is very simple.  Both of the Jar files created by the build script are executable:

	java.exe -jar xml2csv-v0.2.jar
	java.exe -jar xml2csv-standalone-v0.2.jar
	
Will run the application and, in the case of no parameters being specified, show a usage message explaining all the different parameters.

To run a conversion, use the following form:
	
	java.exe -jar xml2csv-standalone-v0.2.jar -c configuration file -o output_directory  input_directory

For example:

	java.exe -jar xml2csv-standalone-v0.2.jar -c familyExtract.xml -o output input1 input2 inputN

## Creating a configuration file

The configuration file is an XML file.  All the xml2csv elements are defined in a single namespace `http://locima.com/xml2csv/MappingConfiguration`.  It is advisable to create your configuration file using a prefixed namespace for xml2csv elements, so the default namespace can be used for your input files.

If you want your IDE to help you create and edit files, then the XML Schema (XSD) file that contains descriptions of all the elements is here: [MappingConfiguration.xsd](https://github.com/andybrodie/xml2csv/blob/master/src/com/locima/xml2csv/inputparser/xml/MappingConfiguration.xsd).

### Creating an empty configuration file

Here's an empty configuration file: 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<m:MappingConfiguration
	xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
</m:MappingConfiguration>
```

### Your first mapping

Let's create a sample XML document `People.xml` from which we're going to extract some CSV files:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<people>
	<person lastname="Smith">
		<firstname>Bob</firstname>
		<age>30</age>
	</person>
	<person lastname="Jones">
		<firstname>Wendy</firstname>
		<age>31</age>
	</person>
</people>
```

This XML file defines two people, Bob Smith (aged 30) and Wendy Jones (aged 31).

Let's say I want my output, `People.csv`, to be in this format:

	Last Name,First Name,Age
	Smith,Bob,30
	Jones,Wendy,31
	
This is the mapping, `PeopleConfig.xml`, that will produce that output:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<m:MappingList mappingRoot="/people/person" name="People">
		<m:Mapping name="Last Name" xPath="@lastname" />
		<m:Mapping name="First Name" xPath="firstname" />
		<m:Mapping name="Age" xPath="age" />
	</m:MappingList>
</m:MappingConfiguration>
```

To run this for yourself, let's say we create a working directory `working`, either `~/working` or
`%USER_PROFILE%\working`.  Save `xml2csv-standalone.jar` and `People.xml` in a subdirectory called `input`, store `PeopleConfig.xml` in `working` and create an `output` folder.

	working
	│   PeopleConfig.xml
	│   xml2csv-standalone.jar
	│
	├───input
	│       People.xml
	│
	└───output
   
To run the conversion use the following command line, from your `working` directory:

	java -jar xml2csv-standalone.jar -c PeopleConfig.xml -i input -o output

If everything worked correctly, then there will be no output on the console.  If you look in the `output` directory then you will be a new file `People.csv`, containing the output we wanted.