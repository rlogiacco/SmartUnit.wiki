It might be useful for troubleshooting to get a screenshot of your web browser when a Selenium test fails.

This library provides a useful TestRule implementation in the `ScreenshotTestRule` class you can use to get those screenshots easily (this class *can* be used in conjunction with the `SharedWebDriver` class).

Please note screenshots are captured only for failing tests and the images are located in the output folder under a name screenshot-*failing test method name*.png.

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

If your test cases don't use the `SharedWebDriver` implementation then you must ensure the driver implementation passed to the `ScreenshotTestRule` is the same you are going to use during your tests:

```java
	private WebDriver browser = new FirefoxDriver();

	@Rule
	public final ScreenShotRule screenshoter = new ScreenshotTestRule(browser);
	
	@Test
	public void testGoogle() throws Exception {
		browser.get("http://www.google.com");
		assertEquals("http://www.google.com", browser.getCurrentUrl());
	}

	@Test
	public void testGithub() throws Exception {
		browser.get("http://www.github.com");
		assertEquals("http://www.github.com", browser.getCurrentUrl());
	}
```

You can specify the output folder during rule creation otherwise the default *target/surefire-reports/* will be used.

```java
	@Rule
	public final ScreenShotRule screenshoter = new ScreenshotTestRule(driver, "some/absolute/or/relative/path/");
```