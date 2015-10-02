#Quick start guide to setting up a test automation project and using the Portal Framework and PortalDriver. Written for Visual Studio 2013 or above, and using Git.

##  Test Data

The first task is to identify a suitable store to serve as your test data.  This store should be backed up, and if necessary, restored to provide a clean slate to work in.  This test data should contain test user accounts at a minimum.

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

2.  Use NuGet Package Manager or other means to install reference for NUnit 2.6.3 or higher.

3.  Add references to CCWebUIAuto, ClickSeleniumFramework, and CommonUtilities (build artifacts created by above framework repositories).

4.  Create folders for your page objects (i.e. PageObjects or IRBStore), your test cases (i.e. TestCases), and helper classes for miscellaneous purposes (i.e. Helpers)

5.  Add AutoConfig.xml found under Portal-Selenium-Framework to this project.  

6.  Edit the xml file with value for which browser you will be using in Browser.  Valid values are Firefox, Chrome.  IE is valid, but not supported at the moment.

7.  Specify the site under test in WebServer.  Use the fully qualified URL.

8.  Specify a valid location for DebugLogLocation.  Create this directory if it does not already exist.

9.  The first class to add is to store the users you will use in your test automation.  Create a class called Users.cs under your Helpers folder.

10.  Add static UserAccount references for user accounts that you will be using for testing.  See an example below:

````C#
public class Users  
{
        public static readonly UserAccount Admin = new UserAccount("administrator", "1234");  
        public static readonly UserAccount Pi = new UserAccount("pi", "1234");  
        public static readonly UserAccount Irbd = new UserAccount("irbd", "1234");  
        public static readonly UserAccount Comm4 = new UserAccount("comm4", "1234");  
        public static readonly UserAccount Irbc = new UserAccount("irbc", "1234");  
        public static readonly UserAccount Irbcomm1 = new UserAccount("irbcomm1", "1234");  
}
````

11.  