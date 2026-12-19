# Java Web Development Setup — NetBeans + Tomcat 11

<p align="center">
  <img alt="Java 17" src="https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Apache NetBeans 32" src="https://img.shields.io/badge/NetBeans-32-1B6AC6?style=for-the-badge&logo=apachenetbeanside&logoColor=white">
  <img alt="Apache Maven 3.9.16" src="https://img.shields.io/badge/Maven-3.9.16-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white">
  <img alt="Apache Tomcat 11.0.30" src="https://img.shields.io/badge/Tomcat-11.0.30-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black">
  <img alt="Jakarta EE 11" src="https://img.shields.io/badge/Jakarta_EE-11-5A2D7A?style=for-the-badge">
  <img alt="Packaging WAR" src="https://img.shields.io/badge/Packaging-WAR-2E7D32?style=for-the-badge">
</p>

A step-by-step guide to setting up a Java Web Development environment on Windows using JDK 17, Apache NetBeans, Maven, and Apache Tomcat 11.

## Contents

- [Development Environment](#development-environment)
- [1. Installation](#1-installation)
- [2. Configure Tomcat](#2-configure-tomcat)
- [3. Create a Java Web Application](#3-create-a-java-web-application)
- [4. Understand the Project Structure](#4-understand-the-project-structure)
- [5. Create Your First Servlet](#5-create-your-first-servlet)
- [6. Run the Application](#6-run-the-application)
- [7. Troubleshooting](#7-troubleshooting)
- [8. Screenshots](#8-screenshots)

---

## Development Environment

| Software | Version |
|---|---|
| Operating System | Windows 11 |
| Java JDK | 17 |
| IDE | Apache NetBeans 32 |
| Maven | 3.9.16 |
| Apache Tomcat | 11.0.30 |
| Project Type | Maven Web Application |
| Packaging | WAR |

---

## 1. Installation

<details>
<summary><strong>1.1 Install Java JDK 17</strong></summary>

### Download

Visit [Oracle JDK 17 Downloads](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).

1. Download the Windows x64 installer.
2. Run the installer.
3. Complete the installation.

### Configure Environment Variables

Set the following system environment variable:

```text
JAVA_HOME=C:\Program Files\Java\jdk-17
```

Add this to your system `Path`:

```text
%JAVA_HOME%\bin
```

### Verify Installation

Open CMD:

```cmd
java -version
javac -version
```

Both commands should report Java 17.

</details>

<details>
<summary><strong>1.2 Install Apache NetBeans 32</strong></summary>

### Download

Visit [Apache NetBeans Downloads](https://netbeans.apache.org/front/main/download/).

1. Download the Windows installer.
2. Run the installer.
3. Follow the installation wizard.
4. Launch NetBeans.

### Verify Installation

Open NetBeans and confirm that the IDE starts successfully.

**Note:** NetBeans can use its bundled JDK to run the IDE. Your projects and Maven can use a separately installed JDK 17.

</details>

<details>
<summary><strong>1.3 Install Apache Tomcat 11</strong></summary>

### Download

Visit [Apache Tomcat 11 Downloads](https://tomcat.apache.org/download-11.cgi).

1. Navigate to **Binary Distributions → Core**.
2. Download the **64-bit Windows ZIP**.
3. Extract the ZIP archive.

### Installation Directory

```text
C:\tomcat\apache-tomcat-11.0.30
```

The extracted directory should contain:

```text
apache-tomcat-11.0.30/
├── bin/
├── conf/
├── lib/
├── logs/
├── temp/
├── webapps/
└── work/
```

</details>

<details>
<summary><strong>1.4 Verify Maven Installation</strong></summary>

NetBeans includes a bundled Maven installation.

Open CMD and run:

```cmd
"C:\Program Files\Apache NetBeans\java\maven\bin\mvn.cmd" -version
```

Expected output should include:

```text
Apache Maven 3.9.16
Java version: 17.0.12
```

Your exact patch version may differ.

</details>

---

## 2. Configure Tomcat

### 2.1 Start Tomcat Manually

Open CMD and navigate to the Tomcat `bin` directory:

```cmd
cd /d C:\tomcat\apache-tomcat-11.0.30\bin
```

Start Tomcat:

```cmd
startup.bat
```

Open the browser:

[http://localhost:8080](http://localhost:8080)

You should see the Apache Tomcat welcome page.

<details open>
<summary><strong>Preview</strong></summary>

![Tomcat welcome page](screenshots/tomcat_port8080.png)

</details>

To stop Tomcat:

```cmd
shutdown.bat
```

### 2.2 Register Tomcat in NetBeans

1. Open NetBeans.
2. Navigate to **Services → Servers**.
3. Right-click Servers → Add Server.
4. Select **Apache Tomcat or TomEE**.
5. Enter the installation directory:

```text
C:\tomcat\apache-tomcat-11.0.30
```

6. Complete the registration.
7. Start Tomcat through NetBeans.

**Important:** If port 8080 is already in use, stop the manually started Tomcat before starting it through NetBeans.

<details open>
<summary><strong>Preview</strong></summary>

![Tomcat server configuration](screenshots/config-tomcat.png)

</details>

---

## 3. Create a Java Web Application

1. Open NetBeans.
2. Select **File → New Project**.
3. Choose:
   - Category: Java with Maven
   - Project: Web Application
4. Click Next.

<details open>
<summary><strong>Preview</strong></summary>

![New project wizard](screenshots/createapp.png)

</details>

### Project Configuration

| Field | Example |
|---|---|
| Project Name | MyWebApp |
| Group ID | com.mycompany |
| Version | 1.0-SNAPSHOT |
| Packaging | WAR |

<details open>
<summary><strong>Preview</strong></summary>

![Project configuration](screenshots/createapp1.png)

</details>

5. Select Apache Tomcat 11 as the server.
6. Select a compatible Jakarta EE profile if prompted.
7. Click Finish.

<details open>
<summary><strong>Preview</strong></summary>

![Server selection](screenshots/createapp2.png)

</details>

---

## 4. Understand the Project Structure

```text
MyWebApp/
│
├── Source Packages/
│   └── com.mycompany.mywebapp/
│
├── Web Pages/
│   ├── WEB-INF/
│   └── index.html
│
├── Dependencies/
│
└── Project Files/
    └── pom.xml
```

| Directory | Purpose |
|---|---|
| Source Packages | Java Servlets and application logic |
| Web Pages | HTML, CSS, JavaScript and JSP |
| WEB-INF | Web application configuration |
| Dependencies | External libraries |
| pom.xml | Maven dependencies and build configuration |

---

## 5. Create Your First Servlet

1. Right-click **Source Packages**.
2. Select **New → Servlet**.
3. Enter the class name: `HelloServlet`.
4. Set the package to `com.mycompany.mywebapp`.
5. Leave the URL pattern as the default `/HelloServlet`. You can switch it to `/hello` later in [Section 6](#6-run-the-application).
6. Click Finish.

<details open>
<summary><strong>Preview</strong></summary>

![Servlet creation](screenshots/servelet.png)
![Servlet configuration](screenshots/servelet1.png)

</details>

### Important: Servlet Imports

Tomcat 11 uses the Jakarta namespace.

Use:

```java
import jakarta.servlet.*;
import jakarta.servlet.http.*;
```

Do not use:

```java
import javax.servlet.*;
import javax.servlet.http.*;
```

The older `javax.servlet` namespace is used by Tomcat 9 and earlier Servlet-based applications.

---

## 6. Run the Application

1. Right-click your project.
2. Select **Clean and Build**.
3. Right-click again.
4. Select **Run**.

**Clean and Build** compiles the project and produces the deployable `target/MyWebApp.war` file.

### Application URL

[http://localhost:8080/MyWebApp/](http://localhost:8080/MyWebApp/)

<details open>
<summary><strong>Preview</strong></summary>

![Application preview](screenshots/preview.png)

</details>

### Servlet URL

NetBeans writes the Servlet mapping as an annotation above the class in `HelloServlet.java`:

```java
@WebServlet(name = "HelloServlet", urlPatterns = {"/HelloServlet"})
```

- `name` is the Servlet's internal name.
- `urlPatterns` is the path after the project name that opens this Servlet.

#### Option A — Keep the default URL

If you left the wizard's default in step 5, no code change is needed. Clean and Build, Run, then open:

[http://localhost:8080/MyWebApp/HelloServlet](http://localhost:8080/MyWebApp/HelloServlet)

#### Option B — Use a custom URL (`/hello`)

Open `HelloServlet.java` and change only the `urlPatterns` value:

```java
@WebServlet(name = "HelloServlet", urlPatterns = {"/hello"})
```

Clean and Build, Run, then open:

[http://localhost:8080/MyWebApp/hello](http://localhost:8080/MyWebApp/hello)

**Expected Servlet output (both options):**

```text
Servlet HelloServlet at /MyWebApp
```

<details open>
<summary><strong>Preview</strong></summary>

![Servlet preview](screenshots/preview2.png)

</details>

---

## 7. Troubleshooting

| Problem | Possible Solution |
|---|---|
| Java command not recognized | Check JAVA_HOME and Path |
| Port 8080 already in use | Stop the other Tomcat instance |
| Servlet class not found | Check imports and Maven dependencies |
| Application deployment fails | Check Tomcat logs |
| Wrong Servlet namespace | Use jakarta.servlet with Tomcat 11 |
| Maven uses the wrong JDK | Check Maven's Java home |
| WAR file not generated | Run Clean and Build and confirm `<packaging>war</packaging>` in `pom.xml` |

### Tomcat Logs

```text
C:\tomcat\apache-tomcat-11.0.30\logs
```

Check the latest log files when deployment fails.

---


**Purpose:** A reusable setup guide for Java Web Development using Servlets, JSP, Maven, and Apache Tomcat.
