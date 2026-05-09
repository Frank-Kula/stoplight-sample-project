# Petstore API - Introduction

## Overview

The Petstore API is a sample API project designed to demonstrate the Stoplight Studio project structure and the `.stoplight.json → toc.json` migration workflow.

## Project Structure

This project follows the standard Stoplight Studio layout:

```
stoplight-sample-project/
├── .stoplight.json        # Stoplight project configuration (main entry)
├── oas/                   # OpenAPI Specification files
│   ├── petstore.yaml      # Main Petstore API spec
│   └── auth.yaml          # Authentication API spec
├── models/                # Reusable JSON Schema models
│   ├── user.json          # User model
│   ├── pet.json           # Pet model
│   └── order.json         # Order model
└── docs/                  # Documentation articles
    ├── introduction.md    # This file
    ├── guidelines.md      # API design guidelines
    └── changelog.md       # Version changelog
```

## Node Types in `.stoplight.json`

| Type | Description | Example |
|------|-------------|---------|
| `http_service` | OpenAPI specification file | `oas/petstore.yaml` |
| `model` | JSON Schema data model | `models/pet.json` |
| `article` | Markdown documentation | `docs/introduction.md` |

## Getting Started

1. Import this project into Spec Mode
2. The `.stoplight.json` will be automatically converted to `toc.json`
3. The file tree will display the project structure based on the node definitions
