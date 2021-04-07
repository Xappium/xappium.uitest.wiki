While Xappium is a UI Testing framework, it is not itself a "Test Framework". In simple terms what this means is that it does not provide a runner to work with the Microsoft.NET.Test.Sdk / `dotnet test`. For this you will need to choose a test framework to work with along with Xappium. The good news is you can use what ever test framework you're already used to. For internal framework assertions, Xappium will automatically discover which UI Test Framework you are using and raise errors naturally to that framework.

## Supported Test Frameworks

* MSTest
* MSpec
* NSpec
* NUnit
* xunit2

## Screenshots

Xappium will automatically split UI Test Screenshots into folders for each test session. Using the XappiumTestBase will help to ensure that each test creates a new test session with Appium thus preserving the screenshots from one test to the next. When possible Xappium will attach screenshots to the test results. At the current time this is only supported for NUnit.

* MSTest - While MSTest itself does support attaching files, we are still looking for a good way of getting the active TestContext to attach the file.
* xunit - Sadly xunit does not currently [allow for file Attachments](https://github.com/xunit/xunit/issues/936). The issue has been closed as nobody has offered to help Brad out. This is something we're hoping will change in time.

## Xappium Helpers

In addition to the base Xappium.UITest library, Xappium currently ships helpers that provide `XappiumTestBase`. This base class is tailored to the specific test framework. This helps ensure that parallelization is disabled since you can only launch the app once across each test. Additionally, this will ensure that the app is started before each test and stopped after each test. This will properly update Appium ensuring that you get a new Test Session assigned which will help preserve screenshots that you take along the way. Currently we have helpers for the 3 most popular test frameworks.