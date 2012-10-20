SmartUnit is intended to be a place where unit test utility and helper classes can be collected to be shared.

The library currently contains utility classes to support:
* testing POJO properties
* testing exceptions
* reusing web browser instances with Selenium
* obtaining web browser screenshots on Selenium based failing tests

## Testing POJO properties
The `BeanPropertiesTester` class is capable to test all your bean setters and getters in one shot:

```java
	@Test
	public void testProperties() throws Exception {
		BeanPropertiesTester tester = new BeanPropertiesTester();
		tester.testAllProperties(AnyBeanClass.class);
	}
```

If needed it can be instructed to exclude some properties, either by type or by name.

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
The `ExceptionTester` class is capable to test all your exception constructors in one shot:

```java
	@Test
	public void testConstructor() throws Exception {
		ExceptionTester tester = new ExceptionTester();
		tester.addMapping(SingletonType.class, SingletonType.getInstance());
		tester.testAllConstructors(SomeException.class);
	}
```

## Reusing web browser with Selenium
Sometimes, mainly for performance reasons, you want to avoid starting a new browser instance for each one of your tests. The `SharedWebDriver` class is what can help you achieve this goal:

```java
	private WebDriver browser;
	
	@Test
	public void testGoogle() throws Exception {
		browser = SharedWebDriver.open();
		browser.get("http://www.google.com");
		assertEquals("http://www.google.com", browser.getCurrentUrl());
	}

	@Test
	public void testGithub() throws Exception {
		browser = SharedWebDriver.open();
		browser.get("http://www.github.com");
		assertEquals("http://www.github.com", browser.getCurrentUrl());
	}
```

## Browser snapshot on failed Selenium tests
It might be useful for troubleshooting to get a screenshot of your web browser when a Selenium test fails. This library provides a useful TestRule implementation in the `ScreenshotTestRule` class you can use to get those screenshots easily (this class *can* be used in conjunction with the `SharedWebDriver` class):

```java
	@Rule
	public final ScreenShotRule screenshoter = new ScreenshotTestRule(SharedWebDriver.open());
	
	@Test
	public void testGoogle() throws Exception {
		browser = SharedWebDriver.open();
		browser.get("http://www.google.com");
	}

	@Test
	public void testGithub() throws Exception {
		browser = SharedWebDriver.open();
		browser.get("http://www.github.com");
	}
```