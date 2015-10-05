#Quick start guide to setting up a test automation project and using the Portal Framework and PortalDriver. Written for Visual Studio 2013 or above, and using Git.

##  Test Data

The first task is to identify a suitable store to serve as your test data.  This store should be backed up, and if necessary, restored to provide a clean slate to work in.  This test data should contain test user accounts at a minimum.

## Cloning and building the framework assemblies.

1.  Clone the Portal-Selenium-Framework repository -- https://github.com/PortalAutomation/Portal-Selenium-Framework.git

2.  Clone the Click-Selenium repository ((PortalDriver) -- https://bitbucket.org/catspit/click-selenium.git

3.  Open the Click-Selenium.csproj in the Click-Selenium repository.

4.  Use NuGet Package Manager or other means to install packages for Newtonsoft.Json, Selenium.Webdriver, Selenium.Support.

5.  Rebuild the Click-Selenium repository and verify there are no errors.

6.  Open the PortalSeleniumFramework project from the Portal-Selenium-Framework repository.

7.  Use NuGet Package Manager or other means to install packages for Selenium.WebDriver, Selenium.Support, and NUnit.

8.  In PortalSeleniumFramework, create another reference to ClickSeleniumFramework.dll which was built from the Click-Selenium project.

9.  Open CommonUtilities.csproj, and build.

10.  Build both PortalSeleniumFrameworkand CommonUtilities projects and verify there are no errors.  You should see output artifacts under shared (..\\..\\shared\).

## Creating the test automation project

1.  Create a Visual Studio C# Project (Class Library)

2.  Use NuGet Package Manager or other means to install reference for NUnit 2.6.3.

3.  Add references to PortalSeleniumFramework, ClickSeleniumFramework, and CommonUtilities (build artifacts created by above framework repositories).

4.  Create folders for your page objects (i.e. PageObjects or IRBStore), your test cases (i.e. TestCases), and helper classes for miscellaneous purposes (i.e. Helpers)

5.  Add AutoConfig.xml found under Portal-Selenium-Framework to this project.    

6.  Edit autoconfig.xml to specify a browser, the site URL to test, and the location of debug log files to be generated in.  Create the debug log directory if necessary.  An example:

````xml
<?xml version="1.0" encoding="utf-8" ?>
<autoConfig>
  <Browser>Firefox</Browser>
  <WebServer>http://irb-deploy/automation2</WebServer>
  <DebugLogLocation>C:\TempLogs</DebugLogLocation>
</autoConfig>
````

7.  Valid values for browser are Firefox, Chrome.  Firefox is a safe choice to begin with.   IE is not supported at the moment.  If using Chrome, you will need the ChromeDriver:  https://sites.google.com/a/chromium.org/chromedriver/downloads

    Note:  Due to numerous updates from browser vendors, it is a good practice to stop automatic updates to stay        with a known version that works with your version of webdriver.  Update your test stack after you have tested the    latest browser updates with your version of Selenium webdriver.

8.  The configuration file is helpful when deploying your test artifacts to remote systems for test execution, but may be cumbersome to some.  Alternatively, you may also create System environment variables in lieu of using an external configuration file.  Create these Windows system environment variables on the relevant PC and they will override the autoconfig settings:

    Browser

    WebServer

    DebugLogLocation  

9.  The first class to add is to store the users you will use in your test automation.  Create a class called Users.cs under your Helpers folder.

10.  Add static UserAccount references for user accounts that you will be using for testing.  See an example below:

````C#
using PortalSeleniumFramework.Helpers;

namespace IRBAutomation.IRBStore
{
    public class Users
    {
        public static readonly UserAccount Admin = new UserAccount("administrator", "1234");
        public static readonly UserAccount Pi = new UserAccount("pi", "1234");
        public static readonly UserAccount Irbd = new UserAccount("irbd", "1234");
        public static readonly UserAccount Comm4 = new UserAccount("comm4", "1234");
        public static readonly UserAccount Irbc = new UserAccount("irbc", "1234");
        public static readonly UserAccount Irbcomm1 = new UserAccount("irbcomm1", "1234");
    }
}
````

11.  Next, write a NUnit test to see if you can log into your site with a specific user, and launch the specified browser.  

12.  Create a public class with an attribute [TestFixture] that inherits from BaseTest found in the Portal Framework.  

13.  Create a public method with the [Test] attribute.

14.  Within this method, add Store.LoginAsUser(Users.Admin) to log into your site.

15.  Add using statements to use NUnit.Framework, the folder which you placed your Users class, and PortalSeleniumFramework.Helpers.

Here is an example of what this may look like.

````C#
using PortalSeleniumFramework.Helpers;
using NUnit.Framework;
using TestProj.Helpers;

namespace TestProj
{
    [TestFixture]
    public class TestSuite1 : BaseTest
    {

        [Test]
        public void TestABC()
        {
            Store.LoginAsUser(Users.Admin);
        }

    }
}
````

*  If you find your browser has launched and logged into your site as an admin user, congratulations!!!  Your next steps will be to use PortalDriver and Portal Framework page objects to create more robust tests.  See the IRB-Sample-Project repository for ideas on page objects and test case structure:  https://github.com/PortalAutomation/IRB-Sample-Project



