# Shop Management System

A Java Swing desktop application for running a shop. Customers can create an account, browse products, make purchases, and review their purchase history. Employees can look up customers and manage inventory. Access to employee records depends on the signed-in employee's role.

## Run locally

You need a Java Development Kit with `javac` and `java` on your PATH, a running MySQL server, and a MySQL Connector/J JAR that includes the driver class `com.mysql.jdbc.Driver`.

1. Open a MySQL client from the project root and run the following commands to create the database and load the sample data.

   ```sql
   CREATE DATABASE f1;
   USE f1;
   SOURCE sql/f1.sql
   ```

2. Set the database connection in [Database.java](attr/Database.java). The default URL is `jdbc:mysql://localhost:3306/f1`, with username `root` and an empty password.

3. In PowerShell, run the following from the project root. Replace the sample JAR path with the location of your Connector/J download.

   ```powershell
   $env:CLASSPATH = ".;C:\drivers\mysql-connector-java.jar"
   .\run.bat
   ```

4. At the login screen, sign up to try the customer workflow. To explore the employee workflow, use a user ID from the `employee` table and its matching password from the `login` table in [the sample data](sql/f1.sql).

## Screenshots

[Login screen](screenshots/login_page.jpg) · [Dashboard](screenshots/dashboard.jpg) · [Products](screenshots/products.jpg) · [Purchase history](screenshots/history.jpg)

## Author

Robert
