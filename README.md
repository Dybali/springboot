# SpringBoot Project

This is a simple Spring Boot application for the i2i Academy project.

## Project Overview

- Java 17
- Spring Boot 4.1.0
- Uses `spring-boot-starter-webmvc`
- Contains a basic welcome controller and application entry point

## Run Locally

From the `springboot` directory:

```powershell
./mvnw.cmd spring-boot:run
```

Or build and run the JAR:

```powershell
./mvnw.cmd clean package
java -jar target/springboot-0.0.1-SNAPSHOT.jar
```

## Tests

```powershell
./mvnw.cmd test
```

## Notes

The current project folder is not yet a Git repository. To initialize Git, add a remote, and push to GitHub, run:

```powershell
git init
git add .
git commit -m "Add project README"
git remote add origin <your-github-repo-url>
git branch -M main
git push -u origin main
```
