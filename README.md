# Login & Registration System (Servlets + JSP + MySQL)

This repository demonstrates how to build and deploy a **Java web application** for user login and registration using **Servlets, JSP, and MySQL**.  
It also shows how to configure the database, deploy on Tomcat, and manage sessions securely.

---

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Database Setup](#database-setup)  
3. [Project Structure](#project-structure)  
4. [Configuration](#configuration)  
5. [Build & Deployment](#build--deployment)  
6. [Build & Deploy Commands](#build--deploy-commands)  
7. [Application Flow](#application-flow)  
8. [Usage](#usage)  
9. [Troubleshooting](#troubleshooting)  

---

## Prerequisites

- Java 11 or higher  
- Apache Tomcat 9+  
- MySQL 8.0+  
- MySQL Connector/J driver (`mysql-connector-j-8.x.jar`)  
- IDE such as Eclipse or IntelliJ IDEA 

---

## Database Setup

1. Start MySQL server.  
2. Create the database and table:

```sql
CREATE DATABASE userdb;

USE userdb;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON userdb.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
```

---

## Project Structure

```
login-registration-system/
├── src/
│   └── com/example/
│       ├── model/User.java
│       ├── dao/UserDAO.java
│       └── servlet/
│           ├── LoginServlet.java
│           ├── RegisterServlet.java
│           └── LogoutServlet.java
├── WebContent/ (or src/main/webapp if Maven)
│   ├── WEB-INF/web.xml
│   ├── login.jsp
│   ├── register.jsp
│   ├── home.jsp
│   └── error.jsp
├── database.properties
├── pom.xml (optional if Maven)
└── README.md
```

---

## Configuration

Update `database.properties` with your MySQL details:

```bash
db.driver=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://localhost:3306/userdb?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
db.username=appuser
db.password=password
```

---

## Build and Deployment

**Option A: Dynamic Web Project (no Maven)**

  - Import the project into Eclipse.

  - Add `mysql-connector-j-8.x.jar` to `WebContent/WEB-INF/lib`.

  - Configure Tomcat in Eclipse.

  - Right-click the project → Run on Server.

**Option B: Maven**

1. Run:

```bash
mvn clean package
```

2. Copy the generated WAR file to Tomcat’s `webapps/` directory.

3. Start Tomcat and open:
   
```bash
http://localhost:8080/login-registration-system/
```

**Build & Deploy Commands**

1. Clean and Build WAR:
   
```bash
mvn clean package
```

2. Deploy WAR to Tomcat:
   
```bash
cp target/login-registration-system.war $TOMCAT_HOME/webapps/
```

3. Start Tomcat:
   
```bash
cd $TOMCAT_HOME/bin
./startup.sh   # (Linux/Mac)
startup.bat    # (Windows)
```

4. Access Application:
   
```bash
http://localhost:8080/login-registration-system/
```


5. Redeploy after changes:
   
```bash
mvn clean package
cp target/login-registration-system.war $TOMCAT_HOME/webapps/
./shutdown.sh   # stop Tomcat
./startup.sh    # restart Tomcat
```
**Application Flow**

1. Registration

   - User fills `register.jsp`

   - `RegisterServlet` validates and stores data in DB
     ![Regisration Page](images/register-page.png)

2. Login

   - User fills `login.jsp`

   - `LoginServlet` verifies credentials → starts session
     ![Login Page](images/login-page.png)

3. Dashboard/Home

   - Accessible only for logged-in users

   - Displays user profile info
     ![Welcome Page](images/welcome-page.png)

4. Logout

   - `LogoutServlet` invalidates session

   - Redirects back to login page
     ![Logged out alert](images/logout.png)

**Usage**

   - Navigate to: `http://localhost:8080/login-registration-system/login`

   - Register a new account → login → go to dashboard

   - Use Logout link to end the session

**Troubleshooting**

  - Database Connection Error → Verify MySQL is running and credentials are correct in `database.properties`.

  - 404 Not Found → Check servlet mappings in `web.xml`.

  - 500 Internal Server Error → Inspect Tomcat logs (`logs/catalina.out`).

  - ClassNotFoundException → Ensure `mysql-connector-j` JAR is in `lib/` or Maven dependencies.

