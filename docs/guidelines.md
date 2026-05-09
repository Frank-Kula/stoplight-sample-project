# API Design Guidelines

## General Principles

1. **Consistent naming**: Use lowercase with hyphens for paths (`/pet-store`), camelCase for properties
2. **Versioning**: Always include a version in the URL path (`/v1/`)
3. **Pagination**: Use `limit` and `offset` query parameters for list endpoints
4. **Error format**: Return consistent error objects with `code`, `message`, and optional `details`

## OpenAPI Rules

- Every operation must have a unique `operationId`
- All endpoints must have a `summary` and `description`
- Use `$ref` to reference shared schemas from the `models/` directory
- Security schemes must be defined in `components/securitySchemes`

## Naming Conventions

| Resource | Field | Convention | Example |
|----------|-------|------------|---------|
| Path | Resource name | kebab-case, plural | `/pets`, `/pet-store` |
| Query | Filter param | snake_case | `created_after` |
| Body | Property | snake_case | `photo_urls` |
| Schema | Definition | PascalCase | `PetCreate`, `OrderList` |

## Response Codes

| Code | Meaning |
|------|---------|
| 200 | Successful GET/PUT/PATCH |
| 201 | Successful POST (created) |
| 204 | Successful DELETE (no content) |
| 400 | Invalid request body/params |
| 401 | Not authenticated |
| 403 | Not authorized |
| 404 | Resource not found |
| 409 | Conflict (e.g., duplicate) |
| 500 | Internal server error |
