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