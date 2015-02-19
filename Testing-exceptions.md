The `ConstructorsTester` class is capable to test all your exception constructors.

##Rationale
Exception classes are usually left untested because most of the times you only create them to capture specific exception types. In those cases you only create the class and the few overloaded constructors necessary to pass the parameters to the superclass.

The idea here is that you should still cover those classes with unit tests ensuring those constructors work as expected: create a new instance of your exception.

## Basic usage
To test all constructors in a exception of type `SomeException` in one shot:

```java
	@Test
	public void test() throws Exception {
		// Pre 0.9.0
		ConstructorsTester tester = new ConstructorsTester();
		tester.testAll(SomeException.class);
		// Since 0.9.0
		new ConstructorsTester().testAll(SomeException.class);
	}
```

### Under the hood
To achieve this goal Java introspection and reflection APIs are used to scan exception and test values are used to test your non empty constructors. The following list represents data types the `ExceptionTester` is capable to test without any specific configuration:

* all primitive types (`byte`, `short`, `long`, etc) and all they wrapper classes (`Boolean`, `Integer`, etc)
* all collections API types (`Collection`, `Map`, `List`, `Set`, `SortedSet`, `SortedMap`, etc)
* date and time types (`java.sql.Date`, `java.sql.Time`, `java.sql.Timestamp`)
* Java locales (`java.util.Locale`)
* threading types (`java.lang.Thread` and `java.lang.Runable`)
* **any custom type providing a no argument public constructor**

## Advanced usage
If your exception provides constructor(s) using parameters of other types than the supported ones you should provide test values for those specific types.

```java
	// Pre 0.9.0
	ConstructorsTester tester = new ConstructorsTester();
	tester.addMapping(SingletonType.class, SingletonType.getInstance());
	tester.testAll(SomeException.class);
	// Since 0.9.0
	new ConstructorsTester().addMapping(SingletonType.class, SingletonType.getInstance()).testAll(SomeException.class);
```

In case some constructors can't be tested, may be because you are providing a parameter which is not stored as instance variable, you can set the `ExceptionTester` to be **lenient**:


```java
	@Test
	public void test() throws Exception {
		// Pre 0.9.0
		ConstructorsTester tester = new ConstructorsTester();
		tester.testAll(SomeException.class, true);
		// Since 0.9.0
		new ConstructorsTester().testAll(SomeException.class, true);
	}
```