SmartUnit is intended to be a place where unit test utility and helper classes can be collected to be shared.

The library currently contains utility classes to support:
* [testing POJOs properties](wiki/Testing-POJOs-properties)
* [testing exceptions](wiki/Testing-exceptions)
* [reusing web browser instances with Selenium](wiki/Selenium-shared-WebDriver)
* [capturing web browser screenshots on Selenium based failing tests](wiki/Capture-browser-screenshot-on-failures)

SmartUnit artifacts, including sources and javadocs, are available on the central Maven repository, just add the following dependency to your POM:

```xml
<dependency>
  <groupId>org.agileware</groupId>
  <artifactId>smartunit</artifactId>
  <version>0.10.2</version>
  <scope>test</scope>
</dependency>
```

Please verify the latest available version by checking the [central Maven repository](http://search.maven.org/#search%7Cga%7C1%7Csmartunit).

To use any of the classes in the `org.agileware.test.web` package you need to add Selenium dependency to your POM by yourself: that dependency is optional for SmartUnit.

### Fluent
A recent contribution have upgraded the API to support fluent coding: this means that starting from version 0.9.0 your code can be a lot more compact! See the updated snippets in this wiki for usage examples.