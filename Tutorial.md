#Tutorial
This page, and the various pages linked from it, provided a tutorial that will allow you to get started with xml2csv and understand how to configure it to do what you want.

## Downloading xml2csv
xml2csv releases are available from this site. You [download the latest release](https://github.com/andybrodie/xml2csv/releases/latest) or clone to your own machine and build.

To build xml2csv, you will need:

1. [Apache Ant](http://ant.apache.org/), suggested version 1.9.4, but 1.6 onwards should be ok.
2. [Apache Ivy](http://ant.apache.org/ivy/), suggested version 2.4.0.

All other dependencies are downloaded by Ivy.

To build xml2csv, run ant in the root directory of the cloned project.  The default target, `build`, will download all the dependencies using Ivy then compile the source code to a `bin` directory.

If you want to build the standalone jar, then use `ant build-standalone-jar`.  To run the unit tests and get a junit report, run `ant junit-report`.

## How xml2csv works
Running xml2csv requires three things: a configuration file(s), an input directory and an output directory.  You only need to specify the first two of these, the current working directory will be used as the output directory if none is specified.

The input directory is simply where xml2csv will search for XML files to process.  You'll be able to filter to select only XML files that match specific criteria when you learn about configuration files.

The output directory is where all the output CSV files are written.  Each time you run xml2csv any existing output files are overwritten.  An option to append to existing files added if someone requests it.

The configuration file explains to xml2csv how to convert each XML to a CSV file.  Because XML files are hierarchial in natural, and contain many 1..n mappings, in the form of parent->child relationships, it is not necessarily straightforward to create a flat XML file.  The configuration file allows the user to specify which elements and attributes should be used in each output CSV file.

## Running xml2csv
Running xml2csv is very simple.  Both of the Jar files created by the build script are executable:
	`java.exe -jar xml2csv.jar`
	`java.exe -jar xml2csv-STANDALONE.jar`
Will run the application and, in the case of no parameters being specified, show a usage message explaining all the different parameters.

To run a conversion, use the following:
	`java.exe -jar xml2csv.jar -c _configuration file_ -o _output_directory_ -i _input_directory_`
For example:
	`java.exe -jar xml2csv.jar -c familyExtract.xml -o output -i input`

## Creating a configuration file

The configuration file is an XML file.  All the xml2csv elements are defined in a single namespace `http://locima.com/xml2csv/MappingConfiguration`.  It is advisable to create your configuration file using a prefixed namespace for xml2csv elements, so the default namespace can be used for your input files.

If you want your IDE to help you create and edit files, then the XML Schema (XSD) file that contains descriptions of all the elements is here: [MappingConfiguration.xsd](https://github.com/andybrodie/xml2csv/blob/master/src/com/locima/xml2csv/inputparser/xml/MappingConfiguration.xsd).

### Creating an empty configuration file

Here's an empty configuration file: 

	<?xml version="1.0" encoding="UTF-8"?>
	<m:MappingConfiguration
		xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	</m:MappingConfiguration>

### Your first mapping

Let's create a sample XML document `People.xml` from which we're going to extract some CSV files:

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

This XML file defines two people, Bob Smith (aged 30) and Wendy Jones (aged 31).

Let's say I want my output, `People.csv`, to be in this format:

	Last Name,First Name,Age
	Smith,Bob,30
	Jones,Wendy,31
	
This is the mapping, `PeopleConfig.xml`, that will produce that output:

	<?xml version="1.0" encoding="UTF-8"?>
	<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<m:MappingList mappingRoot="/people/person" name="People">
			<m:Mapping name="Last Name" xPath="@lastname" />
			<m:Mapping name="First Name" xPath="firstname" />
			<m:Mapping name="Age" xPath="age" />
		</m:MappingList>
	</m:MappingConfiguration>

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