The `BeanPropertiesTester` provides an easy way to unit test Java accessor methods (you know, those methods that are named after your instance variables and use a `get`, `set` or `is` prefix).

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
		BeanPropertiesTester tester = new BeanPropertiesTester();
		tester.testAllProperties(AnyBeanClass.class);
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
	BeanPropertiesTester tester = new BeanPropertiesTester();
	tester.addMapping(SingletonType.class, SingletonType.getInstance());
```

If needed, the `BeanPropertiesTester` can be instructed to exclude some properties, either by type or by name.

```java
	BeanPropertiesTester tester = new BeanPropertiesTester();
	tester.setNameExclusions("do","not","consider","these","names");
	tester.setTypeExclusions(SomeType.class, SomeOtherType.class);
```

Sometimes your bean uses an attribute (aka instance variable) that has different name than the accessor methods, may be due to Java name restrictions (like for the reserved word `class` for a `getClass` getter method). In such circumstances you can define a *name mapping*:

```java
	BeanPropertiesTester tester = new BeanPropertiesTester();
	// the getClass() and setClass(Class) accessor methods use the clazz attribute 
	tester.setNameMappings(new String[] { "clazz", "class"};
```

Sometimes your bean uses an attribute (aka instance variable) defined in a superclass: you must instruct the tester instance about such situation because the `BeanPropertiesTester` only consider instance variables defined in the class under test by default.

```java
	BeanPropertiesTester tester = new BeanPropertiesTester();
	// Include inherited instance variables for name matching
	tester.testAllProperties(AnyBeanClass.class, false);
```

The two previous special conditions can be combined allowing to map accessor methods onto a non name matching inherited instance variable (please note the use of the hash `#` prefix):

```java
	BeanPropertiesTester tester = new BeanPropertiesTester();
	// When testing the getClass and setClass accessor methods use the inherited clazz field
	tester.setNameMappings(new String[] { "#clazz", "class"};
	tester.testAllProperties(AnyBeanClass.class, false);
```
