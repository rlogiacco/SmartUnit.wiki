SmartUnit is intended to be a place where unit test utility and helper classes can be collected to be shared.

There are two helper classes now in the repository: BeanPropertiesTester and ExceptionTester.

## Testing POJO properties
The BeanPropertiesTester class is capable to test all your bean setters and getters in one shot:

```java
	@Test
	public void testProperties() throws Exception {
		BeanPropertiesTester tester = new BeanPropertiesTester();
		tester.setNameExclusions("do","not","consider","these","names");
		tester.setTypeExclusions(SomeType.class, SomeOtherType.class);
		tester.testAllProperties(AnyBeanClass.class);
	}
```

## Testing Exception classes
The ExceptionTester class is capable to test all your exception constructors in one shot:

```java
	@Test
	public void testConstructor() throws Exception {
		ExceptionTester tester = new ExceptionTester();
		tester.addMapping(SingletonType.class, SingletonType.getInstance());
		tester.testAllConstructors(SomeException.class);
	}
```