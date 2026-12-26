# Microservices Communication

Demo of inter-service communication between Spring Boot microservices using Feign Client.

## Tech stack
- Java, Spring Boot, Spring Cloud OpenFeign
- Maven (multi-module)

## Structure
- `serviceA/` — calling service (Feign client)
- `serviceB/` — called service (REST endpoints)

## How it works
Service A declares a Feign client interface for Service B's REST API; Spring generates the HTTP client at runtime, so calls look like local method invocations.

## Run
Start Service B first, then Service A:

```bash
cd serviceB && mvn spring-boot:run
cd serviceA && mvn spring-boot:run
```
