# Prerequisites
Java Development Kit (JDK) 17 or higher.

MySQL Server.

Maven.

1. Database Configuration
Create a database named ecommerce_db in MySQL:

SQL

CREATE DATABASE ecommerce_db;
Update the src/main/resources/application.properties file with your credentials:

Properties

spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.servlet.multipart.max-file-size=10MB
# 2. Running the Application
Option A: Using an IDE (VS Code / IntelliJ)

# Open the project folder.

Run EcommerceApplication.java as a Java Application.

Option B: Using Command Line (Production Mode)

# Build the project:

Bash

mvnw clean package -DskipTests
Run the JAR file:

Bash

java -jar target/backend-0.0.1-SNAPSHOT.jar

**Access the app at http://localhost:8080.**