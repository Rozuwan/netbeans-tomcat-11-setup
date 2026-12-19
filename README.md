# NetBeans + Tomcat 11 Setup on Windows — Java Web App Guide

<p align="center">
  <img alt="Java 17" src="https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Apache NetBeans 32" src="https://img.shields.io/badge/NetBeans-32-1B6AC6?style=for-the-badge&logo=apachenetbeanside&logoColor=white">
  <img alt="Apache Maven 3.9.16" src="https://img.shields.io/badge/Maven-3.9.16-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white">
  <img alt="Apache Tomcat 11.0.30" src="https://img.shields.io/badge/Tomcat-11.0.30-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black">
  <img alt="Jakarta EE 11" src="https://img.shields.io/badge/Jakarta_EE-11-5A2D7A?style=for-the-badge">
  <img alt="Packaging WAR" src="https://img.shields.io/badge/Packaging-WAR-2E7D32?style=for-the-badge">
  <a href="https://github.com/Rozuwan/netbeans-tomcat-11-setup/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge"></a>
</p>

A step-by-step guide for first-time users on Windows: install JDK 17, Apache NetBeans 32, and Apache Tomcat 11, create a Maven Web Application that packages as a WAR, add your first Jakarta EE 11 Servlet, and run it on `http://localhost:8080`.

**Last updated:** December 19, 2026

## Contents

- [What You'll Build](#what-youll-build)
- [Development Environment](#development-environment)
- [Apache Tomcat Version Compatibility](#apache-tomcat-version-compatibility)
- [Installation](#installation)
- [Configure Apache Tomcat 11](#configure-apache-tomcat-11)
- [Create a Maven Web Application in NetBeans](#create-a-maven-web-application-in-netbeans)
- [Understand the Project Structure](#understand-the-project-structure)
- [Create a Servlet in NetBeans (Jakarta EE 11)](#create-a-servlet-in-netbeans-jakarta-ee-11)
- [Run the Application](#run-the-application)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [References](#references)

## What You'll Build

- A Maven Web Application named `MyWebApp` with WAR packaging
- A `HelloServlet` using the Jakarta Servlet API (`jakarta.servlet`)
- A working local URL: `http://localhost:8080/MyWebApp/hello`
- A deployable WAR file at `target/MyWebApp.war`

**Who this is for:** students and beginners setting up Java web development with NetBeans and Tomcat on Windows for the first time.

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

## Apache Tomcat Version Compatibility

| Tomcat Version | Servlet API | Jakarta EE | Package Namespace | Minimum JDK |
|---|---|---|---|---|
| Tomcat 9 | Servlet 4.0 | Jakarta EE 8 | `javax.servlet` | Java 8 |
| Tomcat 10.0 | Servlet 5.0 | Jakarta EE 9 | `jakarta.servlet` | Java 8 |
| Tomcat 10.1 | Servlet 6.0 | Jakarta EE 10 | `jakarta.servlet` | Java 11 |
| Tomcat 11 | Servlet 6.1 | Jakarta EE 11 | `jakarta.servlet` | Java 17 |

This guide targets **Tomcat 11** with JDK 17. If you use Tomcat 9 or 10, imports and generated Servlet code may differ.

---

## Installation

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

## Configure Apache Tomcat 11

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

![Tomcat welcome page on localhost:8080](screenshots/tomcat_port8080.png)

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

![Tomcat server configuration in NetBeans](screenshots/config-tomcat.png)

</details>

---

## Create a Maven Web Application in NetBeans

1. Open NetBeans.
2. Select **File → New Project**.
3. Choose:
   - Category: Java with Maven
   - Project: Web Application
4. Click Next.

<details open>
<summary><strong>Preview</strong></summary>

![New project wizard in NetBeans](screenshots/createapp.png)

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

![Maven web application project configuration](screenshots/createapp1.png)

</details>

5. Select Apache Tomcat 11 as the server.
6. Select a compatible Jakarta EE profile if prompted.
7. Click Finish.

<details open>
<summary><strong>Preview</strong></summary>

![Server selection for the Maven web application](screenshots/createapp2.png)

</details>

> **Packaging:** The Maven **Web Application** project type generates a WAR project. NetBeans adds `<packaging>war</packaging>` to `pom.xml` automatically, and **Clean and Build** produces `target/MyWebApp.war` for deployment to Tomcat.

---

## Understand the Project Structure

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

### Reference Files

A complete minimal project matching this guide is in [`examples/mywebapp`](https://github.com/Rozuwan/netbeans-tomcat-11-setup/tree/main/examples/mywebapp):

- [`pom.xml`](https://github.com/Rozuwan/netbeans-tomcat-11-setup/blob/main/examples/mywebapp/pom.xml) — WAR packaging and the `jakarta.servlet-api` dependency
- [`HelloServlet.java`](https://github.com/Rozuwan/netbeans-tomcat-11-setup/blob/main/examples/mywebapp/src/main/java/com/mycompany/mywebapp/HelloServlet.java) — Servlet mapped to `/hello`
- [`index.html`](https://github.com/Rozuwan/netbeans-tomcat-11-setup/blob/main/examples/mywebapp/src/main/webapp/index.html) — landing page

Build the example with Maven:

```cmd
cd examples\mywebapp
"C:\Program Files\Apache NetBeans\java\maven\bin\mvn.cmd" clean package
```

The WAR is written to `examples/mywebapp/target/MyWebApp.war`.

---

## Create a Servlet in NetBeans (Jakarta EE 11)

1. Right-click **Source Packages**.
2. Select **New → Servlet**.
3. Enter the class name: `HelloServlet`.
4. Set the package to `com.mycompany.mywebapp`.
5. Leave the URL pattern as the default `/HelloServlet`. You can switch it to `/hello` later in [Section 6](#run-the-application).
6. Click Finish.

<details open>
<summary><strong>Preview</strong></summary>

![Creating a new Servlet in NetBeans](screenshots/servelet.png)
![Servlet name and URL pattern configuration](screenshots/servelet1.png)

</details>

### Important: Servlet Imports

Tomcat 11 uses the Jakarta namespace.

Use:

```java
import jakarta.servlet.*;
import jakarta.servlet.annotation.*;
import jakarta.servlet.http.*;
```

`jakarta.servlet.annotation.*` provides `@WebServlet`.

Do not use:

```java
import javax.servlet.*;
import javax.servlet.http.*;
```

The older `javax.servlet` namespace is used by Tomcat 9 and earlier Servlet-based applications.

---

## Run the Application

1. Right-click your project.
2. Select **Clean and Build**.
3. Right-click again.
4. Select **Run**.

**Clean and Build** compiles the project and produces the deployable `target/MyWebApp.war` file.

### Application URL

[http://localhost:8080/MyWebApp/](http://localhost:8080/MyWebApp/)

<details open>
<summary><strong>Preview</strong></summary>

![MyWebApp running on localhost:8080](screenshots/preview.png)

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

![HelloServlet output in the browser](screenshots/preview2.png)

</details>

---

## Troubleshooting

| Problem | Possible Solution |
|---|---|
| Java command not recognized | Check JAVA_HOME and Path |
| Port 8080 already in use | Stop the other Tomcat instance |
| Servlet class not found | Check imports and Maven dependencies |
| Application deployment fails | Check Tomcat logs |
| Wrong Servlet namespace | Use jakarta.servlet with Tomcat 11 |
| Maven uses the wrong JDK | Check Maven's Java home |
| WAR file not generated | Run Clean and Build and confirm `<packaging>war</packaging>` in `pom.xml` |
| `404` on `/MyWebApp/hello` | Check that `urlPatterns` in `@WebServlet` matches the browser URL; Clean and Build and redeploy |
| `UnsupportedClassVersionError` or `Unsupported major.minor version` | Tomcat is running an older JDK than the compiler; use JDK 17 for both |
| `cannot find symbol: @WebServlet` | Add the `jakarta.servlet-api` dependency to `pom.xml` |
| `ClassNotFoundException` | Run Clean and Build; confirm the Servlet is in package `com.mycompany.mywebapp` |

### Tomcat Logs

```text
C:\tomcat\apache-tomcat-11.0.30\logs
```

Check the latest log files when deployment fails.

---

## FAQ

### Which JDK does Apache Tomcat 11 require?

Tomcat 11 requires Java 17 or newer. This guide uses JDK 17.

### Why do `javax.servlet` imports fail on Tomcat 11?

Tomcat 11 implements Jakarta EE 11, which renamed the Servlet API packages to `jakarta.servlet`. Use `import jakarta.servlet.*;` and `import jakarta.servlet.http.*;` instead.

### What is the default Servlet URL in NetBeans?

NetBeans maps a new `HelloServlet` to `/HelloServlet`, giving `http://localhost:8080/MyWebApp/HelloServlet`. To use a custom path such as `/hello`, change `urlPatterns` to `{"/hello"}` in `HelloServlet.java`.

### Does a Maven Web Application produce a WAR file?

Yes. The NetBeans **Web Application** template adds `<packaging>war</packaging>` to `pom.xml`. Running **Clean and Build** produces `target/MyWebApp.war`, which can be deployed to Tomcat's `webapps` folder.

### Port 8080 is already in use — what should I do?

Stop the other Tomcat instance (run `shutdown.bat` in its `bin` directory) or change Tomcat's connector port in `conf/server.xml`.

### Why does `http://localhost:8080/MyWebApp/hello` return 404?

The `urlPatterns` value in `HelloServlet.java` must match the URL path. Use `@WebServlet(name = "HelloServlet", urlPatterns = {"/hello"})` for `/MyWebApp/hello`, then Clean and Build and Run again.

### Why do I get `UnsupportedClassVersionError` or `Unsupported major.minor version`?

Tomcat is running an older JDK than the one used to compile the Servlet. Point NetBeans and Tomcat at JDK 17, then Clean and Build again.

### Can I use Tomcat 9 or Tomcat 10 with this guide?

This guide targets Tomcat 11 and Jakarta EE 11. Tomcat 9 uses the older `javax.servlet` namespace, and Tomcat 10 uses `jakarta.servlet` with an earlier Jakarta EE version, so generated code may differ.

---

## References

- [Apache Tomcat 11 Documentation](https://tomcat.apache.org/tomcat-11.0-doc/)
- [Apache NetBeans Documentation](https://netbeans.apache.org/)
- [Jakarta Servlet Specification](https://jakarta.ee/specifications/servlet/)
- [Apache Maven WAR Plugin](https://maven.apache.org/plugins/maven-war-plugin/)
- [Oracle JDK 17 Documentation](https://docs.oracle.com/en/java/javase/17/)

---

**Purpose:** A reusable setup guide for Java Web Development using Servlets, JSP, Maven, and Apache Tomcat.

**License:** [MIT](https://github.com/Rozuwan/netbeans-tomcat-11-setup/blob/main/LICENSE)

**Last updated:** December 19, 2026
