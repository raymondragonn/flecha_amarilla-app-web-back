# Flecha Amarilla Invoicing API

REST API for an electronic invoicing (CFDI 4.0) system for Flecha Amarilla. It issues and stamps invoices through the SW Sapiens PAC, renders them as PDF and emails them to the customer. The web front end lives in [raymondragonn/SistemaFacturacionFA](https://github.com/raymondragonn/SistemaFacturacionFA).

**Category:** Work · Invoicing system for Flecha Amarilla
**Status:** Prototype (stamping runs against the SW Sapiens test environment)
**Stack:** Java 17 · Spring Boot 3.4 · Spring Data JPA · MariaDB · JWT (jjwt) · SW Sapiens SDK

## Features

- User registration with bcrypt-hashed passwords, plus JWT generation and validation (`/register`, `/generate-token`, `/validate-token`)
- CFDI 4.0 invoice issuing and stamping from the customer's tax data: RFC, tax regime, CFDI use and postal code (`POST /api/facturaCFDI`)
- PDF generation of the stamped invoice, by XML or by UUID (`POST /api/genPDF`, `POST /api/genPDFUUID`)
- Resending the invoice to the customer's email (`POST /api/sendFacEmail`)
- JPA entities for invoices, receivers, products/services, taxes and the SAT catalogs (payment forms, currency, unit codes, CFDI use, tax regime)
- CORS enabled for the Angular front end on `http://localhost:4200`

## Getting started

Prerequisites: JDK 17 and a MariaDB instance.

1. Create a database called `apispring` (the URL is `spring.datasource.url` in `src/main/resources/application.properties`). Tables are created by Hibernate (`ddl-auto=update`).
2. Set these environment variables: `DB_USERNAME`, `DB_PASSWORD` (MariaDB) and `SW_USER`, `SW_PASSWORD` (SW sapien test account).
3. Run the API (it listens on port 5050):

```bash
./mvnw spring-boot:run
```

Build a jar with `./mvnw clean package`.

## Project structure

```
src/main/java/com/ApiSpringHackathon/demo/
  config/       CORS and password encoder beans
  controller/   auth endpoints and invoicing endpoints (/api)
  model/        JPA entities and SAT catalogs
  repository/   Spring Data repositories
  utils/        JWT helper, JSON conversion, logo used in the PDF
```

## Credits

Team project. Original repository: [Scurvybelt/BackEndFlechaAmarilla](https://github.com/Scurvybelt/BackEndFlechaAmarilla).
