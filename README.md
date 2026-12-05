# Shahid Hussain - Developer Portfolio (Backend API)

[![Backend CI](https://github.com/shahid08569/shahidPorfolioBackend/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/shahid08569/shahidPorfolioBackend/actions/workflows/backend-ci.yml)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-14.0-239120?style=flat&logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-2022-CC292B?style=flat&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

> Enterprise Clean Architecture Web API built with .NET 10, CQRS via MediatR, FluentValidation pipeline behaviors, Entity Framework Core, and JWT authentication.

---

## Architecture Overview

The solution adheres strictly to Clean Architecture (Onion Architecture) principles, enforcing loose coupling and unidirectional dependencies:

```text
ShahidPortfolio.API (Presentation Layer)
       |
       v
ShahidPortfolio.Infrastructure ---> ShahidPortfolio.Application (Use Cases)
       |                                      |
       +-------------------> ShahidPortfolio.Domain (Core Enterprise Entities)
```

### Architectural Highlights

- **CQRS Pattern:** Strict segregation of read operations (Queries) and write operations (Commands) using MediatR handlers.
- **Pipeline Behaviors:** Cross-cutting concerns including request validation via `ValidationBehavior<TRequest, TResponse>` intercept incoming commands before handler execution.
- **Pure Domain Entities:** Clean domain model with EF Core Fluent API configurations (`IEntityTypeConfiguration<T>`) avoiding data annotations pollution.
- **Enterprise Security:** Password hashing using PBKDF2 with HMAC-SHA512 (100,000 iterations), JWT Bearer access tokens, and rotating refresh tokens stored with client fingerprint metadata.
- **Anti-Spam and Rate Limiting:** Fixed-window rate limiter protecting public submission endpoints and invisible honeypot field validation.
- **Resilient Email Dispatcher:** `MailKit` implementation with automatic fallback logging mode when SMTP credentials are not configured.

---

## Solution Structure

```text
shahidPorfolioBackend/
|-- src/
|   |-- ShahidPortfolio.Domain/           # Entities, value objects, domain enums, base entity contracts
|   |-- ShahidPortfolio.Application/      # CQRS commands/queries, MediatR handlers, FluentValidation rules, DTOs
|   |-- ShahidPortfolio.Infrastructure/   # EF Core DbContext, migrations, MailKit, password hasher, JWT generator
|   `-- ShahidPortfolio.API/              # ASP.NET Core controllers, middleware, rate limiting, Swagger UI
|-- tests/
|   `-- ShahidPortfolio.Tests/            # Unit and integration test suite using xUnit, Moq, FluentAssertions
`-- ShahidPortfolio.slnx                  # Solution configuration
```

---

## Getting Started

### Prerequisites

- .NET 10 SDK
- Microsoft SQL Server (LocalDB, SQL Express, or Enterprise)

### Database Configuration

Update the connection string in `src/ShahidPortfolio.API/appsettings.json` if required:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=ShahidPortfolioDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true;"
}
```

*Note: Database migrations apply and initial seed records are created automatically on startup.*

### Running the API

```bash
# Clone the repository
git clone https://github.com/shahid08569/shahidPorfolioBackend.git
cd shahidPorfolioBackend

# Restore dependencies
dotnet restore

# Run the API project
dotnet run --project src/ShahidPortfolio.API
```

The API will be accessible at `http://localhost:5272` (Swagger documentation at `http://localhost:5272/swagger`).

### Running Tests

```bash
dotnet test ShahidPortfolio.slnx
```

---

## API Endpoints

### Public Endpoints

- `GET /api/v1/settings/public` - Site configuration, bio, availability status, active social links.
- `GET /api/v1/projects` - Filterable projects collection with tag and feature queries.
- `GET /api/v1/projects/{slug}` - Project architecture case study and engineering breakdown.
- `GET /api/v1/skills` - Categorized skills matrix (Frontend, Backend, Database, Cloud/DevOps).
- `GET /api/v1/experiences/timeline` - Professional milestone history and academic qualifications.
- `GET /api/v1/testimonials` - Client endorsements and peer recommendations.
- `GET /api/v1/blog` - Published technical articles.
- `GET /api/v1/blog/{slug}` - Full article content with markdown payload.
- `POST /api/v1/contact` - Rate-limited contact message submission with honeypot validation.

### Admin and CMS Endpoints (Authorized)

- `POST /api/v1/auth/login` - Admin authentication returning JWT access and refresh tokens.
- `POST /api/v1/auth/refresh` - Refresh token rotation.
- `GET /api/v1/auth/me` - Authenticated admin profile identity.
- `POST /api/v1/admin/projects` - Create portfolio project.
- `PUT /api/v1/admin/projects/{id}` - Update portfolio project.
- `DELETE /api/v1/admin/projects/{id}` - Delete portfolio project.
- `POST /api/v1/admin/skills` - Add skill entity.
- `DELETE /api/v1/admin/skills/{id}` - Remove skill entity.
- `POST /api/v1/admin/experiences` - Add professional experience.
- `PUT /api/v1/admin/experiences/{id}` - Update professional experience.
- `DELETE /api/v1/admin/experiences/{id}` - Delete professional experience.
- `POST /api/v1/admin/educations` - Add academic qualification.
- `PUT /api/v1/admin/educations/{id}` - Update academic qualification.
- `DELETE /api/v1/admin/educations/{id}` - Delete academic qualification.
- `GET /api/v1/admin/messages` - Retrieve contact inquiries.
- `PUT /api/v1/admin/messages/{id}/read` - Mark contact inquiry as read.
- `DELETE /api/v1/admin/messages/{id}` - Delete contact inquiry.
- `PUT /api/v1/admin/settings` - Update bio, title, location, hero headlines, and social links.
- `POST /api/v1/media/upload` - Upload image asset (.png, .jpg, .webp).
- `POST /api/v1/media/upload-cv` - Upload and link updated CV document.

---

## Default Admin Account (Seeded)

- **Email:** `shahidhussaain08569@gmail.com`
- **Password:** `Admin@Portfolio2026!`

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
