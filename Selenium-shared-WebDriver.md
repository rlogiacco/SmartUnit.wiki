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
Using the standard Selenium `WebDriver` implementations you would see two browser windows getting opened, one per each test method, but the `SharedWebDriver` class realizes a singleton wrapper around your WebDriver of choice, reusing the same browser window over and over.

If you wonder how much time you can shelve from your tests, here are our results measured running the test classes  `org.agileware.test.web.Compare*PerformanceIT.java`:

* Firefox runs in 50,409s, sharing the it runs in 39,854s, a little more than 20% execution time improvement
* Chrome, the fastest one to start, was taking 44,386s, but went down to 33,687s gaining something less than 25%
* InternetExplorer was
* HtmlUnit went from