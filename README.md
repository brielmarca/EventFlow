<h1 align="center">EventFlow</h1>

<h3 align="center">Order Service · Java & Spring Boot · Backend Study Project</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
</p>

> Backend study project for order management with Java and Spring Boot, focused on domain modeling, persistence with Spring Data JPA, and clean project structure.

---

## Overview

EventFlow is an early-stage order service built to practice backend development with the Spring ecosystem. The current code models the `Order` entity and its status lifecycle, with a layered project structure prepared for services, repositories, DTOs and exception handling as the project grows.

## Main Features

- `Order` domain entity with order status modeling
- Persistence layer with Spring Data JPA and PostgreSQL
- Bean Validation for request data
- REST layer foundation with Spring Web MVC
- Layered package structure (`domain`, `service`, `repository`, `dto`, `exception`, `config`)
- Lombok to reduce boilerplate code

## Technology Stack

### Backend

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring%20Data-JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring Data JPA" />
  <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
</p>

### Database / Infrastructure

<p align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</p>

### Security / Integrations

<p align="center">
  <img src="https://img.shields.io/badge/Bean-Validation-009688?style=for-the-badge" alt="Bean Validation" />
  <img src="https://img.shields.io/badge/Lombok-Productivity-BC4521?style=for-the-badge" alt="Lombok" />
</p>

## Architecture

```text
Spring Web MVC ──► Service layer ──► Spring Data JPA repositories ──► PostgreSQL
                        │
                        └──► Domain model (Order entity + status)
```

## How to Run

Requirements: JDK 21 and a PostgreSQL database configured in the application properties.

```bash
./mvnw spring-boot:run
```

Run the tests:

```bash
./mvnw test
```

## Status

In development — backend study project. Domain modeling is in place; API endpoints and business flows are being built incrementally.

## License

This project is for study purposes. No license is granted for reuse without permission.

## Contact

[Portfolio](https://brielmarca-portfolio.pages.dev/) | [LinkedIn](https://www.linkedin.com/in/gabrielmarca/) | [GitHub](https://github.com/brielmarca) | [Email](mailto:brielmarcacontact@gmail.com)
