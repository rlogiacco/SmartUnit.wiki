Sometimes, mainly for performance reasons, you want to avoid starting a new browser instance for each one of your tests. The `SharedWebDriver` class is what can help you achieve this goal:

```java
	private WebDriver browser;
	
	@Test
	public void testGoogle() throws Exception {
		// The `open` method name has been deprecated in favor of the more correct `init`
		browser = SharedWebDriver.init();
		browser.get("http://www.google.com");
		assertEquals("http://www.google.com", browser.getCurrentUrl());
	}

	@Test
	public void testGithub() throws Exception {
		// The `open` method name has been deprecated in favor of the more correct `init`
		browser = SharedWebDriver.init();
		browser.get("http://www.github.com");
		assertEquals("http://www.github.com", browser.getCurrentUrl());
	}
```

Using the standard Selenium `WebDriver` implementations you would see two browser windows getting opened, one per each test method, but the `SharedWebDriver` class realizes a singleton wrapper around your WebDriver of choice, reusing the same browser window over and over.

Obviously you will have to configure the `SharedWebDriver` before using it, and you have a few options on how to do so:
* via a `java.lang.System` property named `selenium.driver` which you can set to the FQN of the delegate implementation class to use (eq `org.openqa.selenium.chrome.ChromeDriver`)
* via a parameter of type `java.lang.Class`
* via a parameter of type `java.lang.String` which value is, once again, the FQN of the delegate class

If you wonder how much time you can shelve from your tests, here are our results measured running the test classes  `org.agileware.test.web.Compare*PerformanceIT.java`:

* **Firefox** runs in `50,409s`, sharing the driver instance it runs in `39,854s`, a little more than `20%` execution time improvement
* **Chrome**, the fastest one to start, was taking `44,386s` to run the tests, but went down to `33,687s` when the web driver sharing was introduced with a gain above `24%` 
* **InternetExplorer**, which is quite fast to start compared to other browsers, was taking a surprising `123,558s`, but went down to `55,598s` with an impressive net gain of `55%`
* **HtmlUnit** on the other hand reported a little speed **loss** of around `7%`, due to the additional synchronization required for the shared instance

So, to summarize:

| Browser | Version      |Variation % |
|---------|:------------:|-----------:|
| Firefox | 40.0.3       |       +20% |
| Chrome  | 45.0.2454    |       +24% |
| IE      | 11           |       +55% |
| HtmlUnit| 2.17         |        -7% |

The above is the outcome of a very simple simulation of 5 tests opening 3 pages, but the results get even better with increasing number of tests: what are you waiting for?