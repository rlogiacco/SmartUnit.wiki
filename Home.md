SmartUnit is intended to be a place where unit test utility and helper classes can be collected to be shared.

The first and only utility now in the repository is the BeanPropertiesTester class which is capable to test all your bean setters and getters in one shot:

```java
	@Test
	public void testProperties() throws Exception {
		BeanPropertiesTester tester = new BeanPropertiesTester();
		tester.setNameExclusions("do","not","consider","these","names");
		tester.setTypeExclusions(SomeType.class, SomeOtherType.class);
		tester.testAllProperties(Simple.class);
	}
```