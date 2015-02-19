The `PropertiesTester` provides an easy way to unit test Java accessor methods (you know, those methods that are named after your instance variables and use a `get`, `set` or `is` prefix). Starting from version 0.9.0, it provides a fluent programming interface as well.

## Rationale
There are a few lines of thinking regarding POJO accessor methods testing:
* some consider them boilerplate code not worth of testing
* some other think accessor methods should be unit tested as everything else
* and some think they should not be considered methods at all excluding them not only from tests but from code coverage reports as well

We think the second bullet point is the right path, but we don't like the idea of having to write tons of silly code to perform such test!

## Basic usage
To test all setters and getters in a POJO of type `AnyBeanClass` in one shot:

```java
	@Test
	public void testProperties() throws Exception {
		PropertiesTester tester = new PropertiesTester();
		tester.testAll(AnyBeanClass.class);
	}
```

### Under the hood
To achieve this goal Java introspection and reflection APIs are used to scan your POJO and test values are used to test your properties. The following list represents data types the `BeanPropertiesTester` is capable to test without any specific configuration:

* all primitive types (`byte`, `short`, `long`, etc) and all they wrapper classes (`Boolean`, `Integer`, etc)
* all collections API types (`Collection`, `Map`, `List`, `Set`, `SortedSet`, `SortedMap`, etc)
* date and time types (`java.sql.Date`, `java.sql.Time`, `java.sql.Timestamp`)
* Java locales (`java.util.Locale`)
* threading types (`java.lang.Thread` and `java.lang.Runable`)
* **any custom type providing a no argument public constructor**

## Advanced usage
If your bean uses properties of other types than the supported ones you should provide test values for those specific types.

```java
	// Pre 0.9.0
	PropertiesTester tester = new PropertiesTester();
	tester.addMapping(SingletonType.class, SingletonType.getInstance());
	tester.testAll(AnyBeanClass.class);
	// Since 0.9.0
	new PropertiesTester().addMapping(SingletonType.class, SingletonType.getInstance()).testAll(AnyBeanClass.class);
```

If needed, the `BeanPropertiesTester` can be instructed to exclude some properties, either by type or by name.

```java
	// Pre 0.9.0
	PropertiesTester tester = new PropertiesTester();
	tester.setNameExclusions("do","not","consider","these","names");
	tester.setTypeExclusions(SomeType.class, SomeOtherType.class);
	tester.testAll(AnyBeanClass.class);
	// Since 0.9.0
	new PropertiesTester().setNameExclusions("do","not","consider","these","names")
		.setTypeExclusions(SomeType.class, SomeOtherType.class).testAll(AnyBeanClass.class);
```

Sometimes your bean uses an attribute (aka instance variable) that has different name than the accessor methods, may be due to Java name restrictions (like for the reserved word `class` for a `getClass` getter method). In such circumstances you can define a *name mapping*:

```java
	// Pre 0.9.0
	PropertiesTester tester = new PropertiesTester();
	// the getClass() and setClass(Class) accessor methods use the clazz attribute 
	tester.setNameMappings(new String[] { "clazz", "class"});
	tester.testAll(AnyBeanClass.class);
	// Since 0.9.0
	new PropertiesTester().setNameMappings(new String[] { "clazz", "class"}).testAll(AnyBeanClass.class);
```

Sometimes your bean uses an attribute (aka instance variable) defined in a superclass: you must instruct the tester instance about such situation because the `BeanPropertiesTester` only consider instance variables defined in the class under test by default.

```java
	PropertiesTester tester = new PropertiesTester();
	// Include inherited instance variables for name matching
	tester.testAll(AnyBeanClass.class, false);
```

The two previous special conditions can be combined allowing to map accessor methods onto a non name matching inherited instance variable (please note the use of the hash `#` prefix):

```java
	// Pre 0.9.0
	PropertiesTester tester = new PropertiesTester();
	// When testing the getClass and setClass accessor methods use the inherited clazz field
	tester.setNameMappings(new String[] { "#clazz", "class"});
	tester.testAll(AnyBeanClass.class, false);
	// Since 0.9.0
	new PropertiesTester().setNameMappings(new String[] { "#clazz", "class"})
		.testAll(AnyBeanClass.class, false);
```
