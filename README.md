# Products Auth API

REST API for a product catalog, with JWT authentication and role-based access.

**Stack:** Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA, PostgreSQL, Swagger

## Getting started

You need JDK 17 or later, Maven and PostgreSQL.

1. Create a local database named `coffee`.
2. Set your database user and password in `src/main/resources/application.properties`.
3. Start the application:

```bash
git clone https://github.com/CaueGrassi7/products-auth-api.git
cd products-auth-api
export JWT_SECRET=$(openssl rand -hex 32)
mvn spring-boot:run
```

The API runs at `http://localhost:8080`, with Swagger UI at `http://localhost:8080/swagger-ui/index.html`. Hibernate creates and updates the tables on startup.

## Endpoints

| Method | Route | Access |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Public |
| `POST` | `/auth/login` | Public |
| `GET` | `/product` | Any authenticated user |
| `POST` | `/product` | `ADMIN` role |

Protected routes expect the token returned by the login in the `Authorization: Bearer <token>` header.
