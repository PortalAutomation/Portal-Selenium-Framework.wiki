#Quick start guide to setting up a test automation project and using the Portal Framework and PortalDriver. Written for Visual Studio 2013 or above, and using Git.


## Cloning and building the framework assemblies.

1.  Clone the Portal-Selenium-Framework repository -- https://github.com/PortalAutomation/Portal-Selenium-Framework.git

2.  Clone the Click-Selenium repository ((PortalDriver) -- https://bitbucket.org/catspit/click-selenium.git

3.  Open the Click-Selenium.csproj in the Click-Selenium repository.

4.  Use NuGet Package Manager or other means to install packages for Newtonsoft.Json, Selenium.Webdriver, Selenium.Support.

5.  Rebuild the Click-Selenium repository and verify there are no errors.

6.  Open the CCAutomationLibararies project from the Portal-Selenium-Framework repository.

7.  Use NuGet Package Manager or other means to install packages for Selenium.WebDriver, Selenium.Support, and NUnit.

8.  In CCAutomationLibraries, create another reference to ClickSeleniumFramework.dll which was built from the Click-Selenium project.

9.  Open CommonUtilities.csproj, and build.

10.  Build both CCAutomationLibraries and CommonUtilities projects and verify there are no errors.  You should see output artifacts under shared (..\\..\\shared\).

## Creating the test automation project

1.  Create a Visual Studio C# Project (Class Library)

 
