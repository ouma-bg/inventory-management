# Inventory Management Web Application

Academic project: product and user CRUD with Jakarta Servlets, JSP and Hibernate.

## What this project demonstrates

Product and user servlets delegate to DAO classes. JSP views live in src/main/webapp. This project produces a WAR for a Jakarta Servlet 5 compatible container, rather than an executable Spring Boot JAR.

## Technology

- Java 17 and Maven
- `jakarta.jakartaee-api`
- `jakarta.servlet-api`
- `jakarta.servlet.jsp-api`
- `jakarta.servlet.jsp.jstl-api`
- `jakarta.servlet.jsp.jstl`
- `hibernate-core`
- `mysql-connector-java`
- `h2`
- `junit`

## Repository layout

| Path | Purpose |
| --- | --- |
| [inventory-management/pom.xml](inventory-management/pom.xml) | Build and dependency definitions |
| [inventory-management/src/main/java/](inventory-management/src/main/java/) | Application source |
| [inventory-management/src/main/resources/hibernate.cfg.xml](inventory-management/src/main/resources/hibernate.cfg.xml) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd inventory-management
mvn clean package -DskipTests
# Deploy target/inventory-management.war to a Jakarta Servlet 5 compatible container
```

## Verification

Run `mvn test` from `inventory-management`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.
