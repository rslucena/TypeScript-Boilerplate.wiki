# Domain Scaffolding (Generator)

To accelerate development and maintain consistency across domain modules, the project includes a CLI generator tool that creates complete CRUD domains in seconds.

## How to use

Run the following command in your terminal:

```bash
bun gen:domain <name>
```

Replace `<name>` with the singular name of your domain (e.g., `product`, `category`, `order`). The name will be used to:
- Create the domain folder structure
- Name the database table (e.g., `product` → table `product`)
- Generate proper imports and references
- Create Swagger tags with capitalized names (e.g., `Product`)

## Generated Structure

The tool automatically creates a **complete CRUD structure** following the project's architectural patterns:

```mermaid
graph TD
    A[bun gen:domain product] --> B[src/domain/product/]
    A --> C[tests/unit/domain/product/]
    
    B --> D[entity.ts]
    B --> E[schema.ts]
    B --> F[routes.ts]
    B --> G[actions/]
    
    G --> H[get-by-id.ts]
    G --> I[get-find-by-params.ts]
    G --> J[post-new-entity.ts]
    G --> K[put-update-entity.ts]
    G --> L[delete-entity.ts]
    
    C --> M[crud.spec.ts]
    
    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#FF9800,stroke:#333,stroke-width:2px,color:#fff
```

### File Details

#### `entity.ts`
Drizzle ORM table definition with:
- Column definitions in a `columns` object
- Table creation with `identifier` (id, timestamps, activated)
- Index setup using `pgIndex`
- TypeScript type inference from table schema

#### `schema.ts`
Zod validation schemas for all operations:
- **headers**: Authentication headers
- **id**: UUID validation for params
- **read**: Query params with pagination support
- **create**: Body validation for POST
- **update**: Partial body validation for PUT
- **delete**: ID-only validation for DELETE

#### `routes.ts`
Fastify routes for complete REST API:
- `GET /ping` - Health check
- `GET /:id` - Retrieve single item (restricted)
- `GET /` - List with filters and pagination (restricted)
- `POST /` - Create new item (restricted)
- `PUT /:id` - Update item (restricted)
- `DELETE /:id` - Delete item (restricted)

All routes include Swagger documentation tags and response schemas.

#### Actions

```mermaid
graph TD
    A[HTTP Request] --> B{Route Handler}
    
    B -->|GET /:id| C[get-by-id.ts]
    B -->|GET /| D[get-find-by-params.ts]
    B -->|POST /| E[post-new-entity.ts]
    B -->|PUT /:id| F[put-update-entity.ts]
    B -->|DELETE /:id| G[delete-entity.ts]
    
    C --> H[1. Validate params]
    C --> I[2. Check cache]
    C --> J[3. Query DB with prepare]
    C --> K[4. Cache result]
    C --> L[5. Return data]
    
    D --> M[1. Validate query]
    D --> N[2. Check cache]
    D --> O[3. Apply filters]
    D --> P[4. Paginate]
    D --> Q[5. Cache & return]
    
    E --> R[1. Validate body]
    E --> S[2. Insert to DB]
    E --> T[3. Invalidate cache]
    E --> U[4. Return via getById]
    
    F --> V[1. Validate params & body]
    F --> W[2. Update in DB]
    F --> X[3. Invalidate cache]
    F --> Y[4. Return via getById]
    
    G --> Z[1. Validate params]
    G --> AA[2. Delete from DB]
    G --> AB[3. Invalidate cache]
    G --> AC[4. Return empty]
    
    style C fill:#4CAF50,stroke:#333,stroke-width:2px
    style D fill:#4CAF50,stroke:#333,stroke-width:2px
    style E fill:#2196F3,stroke:#333,stroke-width:2px
    style F fill:#FF9800,stroke:#333,stroke-width:2px
    style G fill:#f44336,stroke:#333,stroke-width:2px
```

**Action Features:**
- **Validation**: All inputs validated with Zod schemas
- **Caching**: Redis-based caching with TTL (10 minutes)
- **Cache Invalidation**: Automatic cache clearing on mutations
- **Prepared Statements**: Optimized DB queries
- **Error Handling**: Proper HTTP status codes and i18n messages
- **Type Safety**: Full TypeScript inference

## Example Usage

```bash
bun gen:domain category
```

**Output:**
```
🚀 Generating domain: category...
✅ Domain category generated successfully!
📍 Location: src/domain/category
🧪 Test: tests/unit/domain/category/crud.spec.ts
```

### What's Created

- ✅ Complete REST API with 5 endpoints
- ✅ Database table with indexes
- ✅ Request/response validation
- ✅ Automatic caching layer
- ✅ Swagger documentation
- ✅ Test file skeleton
- ✅ Type-safe operations

### Next Steps After Generation

1. **Customize the entity**: Add more columns to `columns` object in `entity.ts`
2. **Enhance validation**: Add custom rules in `schema.ts`
3. **Register routes**: Import and register in your main server file
4. **Write tests**: Implement actual test cases in `crud.spec.ts`
5. **Run migrations**: Generate and run Drizzle migrations

```bash
# Generate migration
bun db:migrate

# Apply to database
bun db:migrate:push
```

## Behavioral Notes

- **Naming Convention**: Use singular form (e.g., `product`, not `products`)
- **Table Names**: Automatically matches domain name
- **Cache Keys**: Generated using `tag()` helper with domain name
- **Idempotent**: Safe to re-run (will overwrite existing files)
- **No Conflicts**: Each domain is isolated in its own folder
