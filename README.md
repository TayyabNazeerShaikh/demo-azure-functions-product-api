# Product Functions App

A serverless product management API built with .NET and Azure Functions (isolated worker model). It exposes HTTP endpoints for CRUD operations on products and includes timer, blob, and queue triggers for background processing.

## Tech stack

- .NET (Azure Functions isolated worker)
- Azure Functions: HTTP, Timer, Blob, and Queue triggers
- Layered structure: Api, Application, Domain, Infrastructure
- xUnit tests in `tests/`

## Project structure

```
src/
  ProductFunctionsApp.Api             Function triggers and host setup
  ProductFunctionsApp.Application     Services, DTOs, and interfaces
  ProductFunctionsApp.Domain          Product entity
  ProductFunctionsApp.Infrastructure  Repository implementation (in-memory)
tests/
  ProductFunctionsApp.Tests           Unit tests
```

## Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/products` | Create a product (returns 201) |
| GET | `/api/products` | List all products |
| GET | `/api/products/{id}` | Get a product by GUID (404 if missing) |
| PUT | `/api/products/{id}` | Update a product (404 if missing) |
| DELETE | `/api/products/{id}` | Delete a product |

## Other triggers

- **Timer (`ProductCountReport`)**: runs every 5 minutes and logs the total product count.
- **Blob (`ProcessProductUpload`)**: triggered by a new blob in the `product-uploads` container. Each line is a CSV row in the form `Name,Description,Price`. Invalid lines are skipped with a warning.
- **Queue (`CreateProductFromQueue`)**: reads `CreateProductDto` messages from `products-to-create`, creates the product, and writes a `ProductProcessedDto` to `products-processed`.

## Getting started

Prerequisites: .NET SDK, Azure Functions Core Tools, and an Azure Storage emulator or account (Azurite works for local runs). Blob and queue triggers need a storage connection.

```bash
dotnet build ProductFunctionsApp.sln
cd src/ProductFunctionsApp.Api
func start
```

Then call `http://localhost:7071/api/products`.

## Notes

- Product data is stored in memory (`InMemoryProductRepository`), so it resets when the host restarts. Swap in a database repository (EF Core, Dapper, or Cosmos DB) for real use.
- The repository is registered as a singleton, which an in-memory store needs.
