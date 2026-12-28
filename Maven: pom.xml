Maven is a build automation and project management tool used in Java applications.

In simple words:

Maven helps us manage our Java project by automatically:
- Downloading required libraries (dependencies).
- Compiling Java source code.
- Running tests.
- Packaging the application into JAR or WAR files.
- Managing project structure.
- Handling different build configurations.
Real-time example
Imagine you are developing an Employee Management System using Java.

Your application needs:
- PostgreSQL database connectivity.
- JDBC.
- JUnit for testing.
- Spring Boot (if you are using it).
Without Maven, you may need to download each JAR file manually and add it to your project.

With Maven, you simply mention the required libraries in pom.xml.

Maven automatically downloads the required libraries and makes them available to your project.
Without Maven
Search for JAR files
Download libraries manually
Add JAR files to the project
With Maven
Declare dependencies in pom.xml

Maven downloads required libraries
Use libraries directly in Java code

2. What is pom.xml?
POM stands for Project Object Model.

pom.xml is the main configuration file of a Maven project.

It contains information about:
- Project name and version.
- Java version.
- Dependencies (external libraries).
- Build configuration.
- Plugins.
- Testing configuration.
- Packaging type.
In simple words:

pom.xml tells Maven what your project needs and how your project should be built.

For example, when you want to use PostgreSQL in your Java application, you declare the PostgreSQL dependency inside pom.xml.

Maven reads that information and downloads the required PostgreSQL driver.
3. Where is pom.xml located?
When you create a Maven project, the project structure looks like this:
EmployeeManagement

 src

 main

 java

 resources


 test


 pom.xml Important




Important folders:
Folder	Purpose
src/main/java	Main Java source code
src/main/resources	Configuration files
src/test/java	Test cases
pom.xml	Maven configuration



4. Understanding pom.xml structure
Let's create a simple pom.xml file.
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.employee</groupId>
    <artifactId>EmployeeManagement</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>


Let's understand each element.
1. project
<project>
</project>


This is the root element of the Maven configuration file.

All Maven project configurations are written inside this element.
2. modelVersion
<modelVersion>4.0.0</modelVersion>


It specifies the version of the POM model that Maven uses.

It is not the Maven software version or your Java version.

Usually, we use 4.0.0.
3. groupId
<groupId>com.employee</groupId>


It identifies the organization or group responsible for the project.

For example:
- com.employee
- com.company
- org.springframework
Think of it as the organization-level identity of your project.
4. artifactId
<artifactId>EmployeeManagement</artifactId>


It identifies the actual project or application.

For example:
- EmployeeManagement
- StudentManagement
- BankingApplication
Difference between groupId and artifactId:
groupId	artifactId
Identifies the organization	Identifies the project
com.employee	EmployeeManagement
5. version
<version>1.0-SNAPSHOT</version>


It specifies the version of your project.

Examples:
- 1.0
- 1.1
- 2.0
What does SNAPSHOT mean?

SNAPSHOT indicates that the project version is still under development and may change.

For example:

1.0-SNAPSHOT → Development version.

1.0 → A released version.
6. properties
<properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>


Properties allow us to define reusable configuration values.

Here:
- maven.compiler.release specifies the Java release version used for compilation.
- project.build.sourceEncoding specifies the character encoding.
For example, if you use Java 17, you can specify 17.

Make sure your installed JDK supports the selected release.
5. What are Dependencies in Maven?
This is one of the most important concepts in Maven.

A dependency is an external library that our Java application needs to perform a particular task.

For example, imagine you want to connect your Java application to PostgreSQL.

Java does not include the PostgreSQL JDBC driver by default.

So, you need to add the PostgreSQL driver as a dependency.
Example: PostgreSQL dependency
<dependencies>

    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.8</version>
    </dependency>

</dependencies>


Let's understand this.
Element	Purpose
dependencies	Container for project dependencies
dependency	Defines one library
groupId	Library's organization
artifactId	Library name
version	Library version
What happens when Maven reads this dependency?
pom.xml

PostgreSQL dependency declared

Maven

Reads dependency details

Maven Central Repository

Downloads the required library

Local Maven Repository

Stores the downloaded library on your computer

Java Application

Can use PostgreSQL JDBC classes


Maven normally downloads dependencies from Maven Central and stores them locally in:
C:\Users\YourName\.m2\repository


This means Maven can reuse downloaded libraries in other projects instead of downloading them every time.
6. What is the Maven Repository?
A repository is a place where Maven stores and retrieves project libraries and build artifacts.

There are three important types.
1. Local Repository
- Located on your computer.
- Stores downloaded dependencies.
- Default location: .m2/repository.
2. Central Repository
- An online repository.
- Contains publicly available Java libraries.
- Maven downloads dependencies from here when needed.
3. Remote Repository
- An additional repository hosted by an organization or another provider.
- Companies may maintain their own repositories.
- Used to share internal libraries and project artifacts.
