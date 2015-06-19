# FAQ & Common Problems

## None of my XPath statements match input documents
You've carefully created a masterpiece of configuration, but every time you run your input document against it an empty file is produced.  xml2csv is completely ignoring the input!

For example:

```xml
<data>
	<name>Andy</name>
	<name>Bob</name>
</data>
```
	
This is my configuration:

```xml
<MappingConfiguration xmlns="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<MappingList mappingRoot="data">
		<Mapping value=name"/>
	</MappingList>
</MappingConfiguration>
```
	
This looks perfectly reasonable, except for one thing: __xml2csv is namespace aware__ and your XPath expressions of `data` and `name` are all in the context of the default namespace __of the configuration file__, which you have set to map to the URI: `xmlns="http://locima.com/xml2csv/MappingConfiguration"`.

There's two ways to fix this.  The bad way is this:

```xml
<data xmlns="http://locima.com/xml2csv/MappingConfiguration">
	<name>Andy</name>
	<name>Bob</name>
</data>
```
	
i.e. change your input XML document so the default namespace is the namespace of the mapping configuration file.  This is obviously a ridiculous thing to do.

The correct way to fix this is to change your configuration file to use a namespace prefix for the mapping configuration:

```xml
<m:MappingConfiguration xmlns:m="http://locima.com/xml2csv/MappingConfiguration" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<m:MappingList mappingRoot="data">
		<m:Mapping value=name"/>
	</m:MappingList>
</m:MappingConfiguration>
```

Now your xml2csv will find and convert your XML document correctly.

## I'm getting a weird behaviour and I want to understand what xml2csv is doing

xml2csv consists of some simple constructs, such as lazy or greedy mappings (see [[Greedy]]) or pivot mappings (see [[Pivot]]).  However, when you start dealing with complex documents or complex configurations, it can be difficult sometimes to work out what's going on.

xml2csv has the capability to output trace information that explains what it is up to at every step of the conversion.  To see this output you need to override the default logging behaviour.

xml2csv uses Qos Logback http://logback.qos.ch/ to manage logging, so you need to understand Logback to enable this.

If you've cloned xml2csv from Github http://github.com/andybrodie/xml2csv then using `testsrc\logback-test.xml` will output a __massive__ amount of trace information to the console:

	java.exe -Dlogback.configurationFile=logback-test.xml -jar xml2csv-standalone.jar _insert your parameters here_
	
The text of this Logback configuration is as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
		</encoder>
	</appender>

	<root level="trace">
		<appender-ref ref="STDOUT" />
	</root>
</configuration>	
```
	
You can configure Logback to write the same information to a file, use the following configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<appender name="FILE" class="ch.qos.logback.core.FileAppender">
		<file>xml2csv.log</file>
		<encoder>
			<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
		</encoder>
	</appender>

	<root level="trace">
		<appender-ref ref="FILE" />
	</root>
</configuration>
```

For more information on configuring Logback, go to http://logback.qos.ch/manual/configuration.html.

## I can't use XPath 2.0 functions in the `fn` namespace.

You need to declare the `fn` namespace as follows in the configuration XML.  For example:

```xml
<m:MappingConfiguration 
	xmlns:m="http://locima.com/xml2csv/MappingConfiguration"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xmlns:fn="http://www.w3.org/2005/xpath-functions">
```
	
## I've found a bug or have ideas for new features.

Get in touch via http://github.com/andybrodie/xml2csv.

## I need guaranteed support or custom extensions written.

Get in touch with Locima directly at `enquiries (at) locima.com`.
