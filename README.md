# Tutorials Ninja Hybrid Automation Framework


## 📖 Overview
This repository contains a robust, industry-standard **Hybrid Automation Framework** designed to test the TutorialsNinja e-commerce application. The framework is built from scratch utilizing **Selenium WebDriver, Java, and TestNG**, and seamlessly blends Data-Driven Testing (DDT) with the **Page Object Model (POM)** and **Page Factory** design patterns for optimal code reusability and maintainability.

## 🛠️ Tech Stack & Architecture
* **Programming Language:** Java (JDK 17 LTS)
* **Automation Tool:** Selenium WebDriver (v4.0.0+)
* **Test Framework:** TestNG
* **Build Management:** Apache Maven
* **Design Patterns:** Page Object Model (POM), Page Factory
* **Data-Driven Testing (DDT):** Apache POI (Reading data from `.xlsx` files)
* **Configuration:** Java Properties (`.properties` files)
* **Reporting:** ExtentReports v5
* **CI/CD Integration:** Git, GitHub, and Jenkins

## 📁 Project Structure

```text
TutorialsNinjaProj
├── src/main/java
│   ├── com.tutorialsninja.qa.config
│   │   └── config.properties              # High-level project settings (URL, Browser)
│   ├── com.tutorialsninja.qa.listeners
│   │   └── MyListeners.java               # TestNG listeners for extent reports & screenshots
│   ├── com.tutorialsninja.qa.pages
│   │   ├── AccountPage.java               # Page Factory locators & Actions
│   │   ├── AccountSuccessPage.java        
│   │   ├── HomePage.java                  
│   │   ├── LoginPage.java                 
│   │   ├── RegisterPage.java              
│   │   └── SearchPage.java                
│   ├── com.tutorialsninja.qa.testdata
│   │   ├── testdata.properties            # Hardcoded/reusable test data strings
│   │   └── TutorialsNinjaTestData.xlsx    # Data-Driven testing (DDT) Excel payload
│   └── com.tutorialsninja.qa.utils
│       ├── ExtentReporter.java            # ExtentReports configuration logic
│       └── Utilities.java                 # Reusable helpers (Excel reader, screenshots, timestamps)
├── src/test/java
│   ├── com.tutorialsninja.qa.base
│   │   └── Base.java                      # Base class to initialize WebDriver & load configs
│   └── com.tutorialsninja.qa.testcases
│       ├── LoginTest.java                 # Login automation scripts
│       ├── RegisterTest.java              # Register automation scripts
│       └── SearchTest.java                # Search automation scripts
├── src/test/resources
│   └── testng.xml                         # TestNG suite execution runner & batch testing
├── Screenshots                            # Automatically stores failed test captures
├── test-output                            
│   └── ExtentReports                      # Auto-generated Extent HTML reports 
└── pom.xml                                # Maven dependencies & Surefire Plugin
🚀 Getting Started
Prerequisites
Java Development Kit (JDK): Ensure Java 17 LTS is installed and configured in your system environment variables.

Maven: Ensure Apache Maven is installed and configured (mvn -version).

IDE: Eclipse IDE or IntelliJ IDEA.

Git: For version control.

Installation & Setup
Clone the repository:

Bash
git clone <your_github_repo_url>
Navigate to the project directory:

Bash
cd TutorialsNinjaProj
Download Dependencies: Let Maven resolve and download all the required libraries (Selenium, TestNG, ExtentReports, POI, etc.) from the pom.xml.

Bash
mvn clean install -DskipTests
🏃‍♂️ Execution
1. Running via IDE (TestNG)
Navigate to src/test/resources/testng.xml.

Right-click on the file -> Run As -> TestNG Suite.

2. Running via Command Line (Maven)
To execute the test suite from the terminal (useful for CI/CD pipelines):

Bash
mvn test
(Note: Ensure the maven-surefire-plugin in the pom.xml is configured to point to src/test/resources/testng.xml)

📊 Reporting & Logs
This framework generates dynamic, visually rich HTML reports using ExtentReports.

Upon test execution completion, navigate to test-output/ExtentReports/.

Open the extentReport.html file in any browser.

Failed Tests: If a test fails, the framework automatically captures a screenshot via the MyListeners.java class and embeds it directly into the Extent Report under the specific failed test step.

👨‍💻 Author
Amar Kumar Mallick




GitHub: @Amar-Mallick
