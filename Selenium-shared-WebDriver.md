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
