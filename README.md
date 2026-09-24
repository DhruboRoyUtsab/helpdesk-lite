# helpdesk-lite

A lightweight REST API for managing helpdesk support tickets, built with [NestJS](https://nestjs.com).

## Features

- Create, read, update, and close support tickets
- Filter tickets by `status` and `priority`
- In-memory ticket storage (no database required)
- Request validation with `class-validator`
- Request logging and uniform response wrapping
- Staff-only endpoints protected by a simple header-based guard

## Tech stack

- [NestJS](https://nestjs.com) 12
- [TypeScript](https://www.typescriptlang.org)
- [class-validator](https://github.com/typestack/class-validator) / [class-transformer](https://github.com/typestack/class-transformer)
- [Vitest](https://vitest.dev) (test tooling configured in `package.json`)

## Project setup

```bash
npm install
```

## Compile and run

```bash
# development
npm run start

# watch mode
npm run start:dev

# production mode
npm run start:prod
```

The server starts on `http://localhost:3000` by default.

## API

### Tickets

| Method | Endpoint | Description | Staff only |
|--------|----------|-------------|------------|
| GET | `/tickets` | List all tickets, optionally filtered by `status` and `priority` | No |
| GET | `/tickets/:id` | Get a single ticket by ID | No |
| POST | `/tickets` | Create a new ticket | No |
| PATCH | `/tickets/:id` | Update an existing ticket (cannot update closed tickets) | Yes |
| PATCH | `/tickets/:id/close` | Close an open ticket | Yes |

### Ticket schema

```typescript
{
  id: number;
  subject: string;
  description: string;
  priority: 'low' | 'medium' | 'high';
  status: 'open' | 'closed';
  createdAt: string; // ISO 8601 date string
}
```

### Create ticket

```bash
curl -X POST http://localhost:3000/tickets \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Printer not working",
    "description": "The office printer on floor 3 is offline.",
    "priority": "high"
  }'
```

### Filter tickets

```bash
curl "http://localhost:3000/tickets?status=open&priority=high"
```

### Update ticket (staff only)

Staff endpoints require the `x-staff-key` header set to `helpdesk-staff-secret`.

```bash
curl -X PATCH http://localhost:3000/tickets/1 \
  -H "Content-Type: application/json" \
  -H "x-staff-key: helpdesk-staff-secret" \
  -d '{ "priority": "medium" }'
```

### Close ticket (staff only)

```bash
curl -X PATCH http://localhost:3000/tickets/1/close \
  -H "x-staff-key: helpdesk-staff-secret"
```

## Project structure

```
src/
├── app.module.ts                  # Root application module
├── main.ts                        # Application bootstrap
├── common/
│   ├── request-logger.middleware.ts
│   └── response.interceptor.ts
└── tickets/
    ├── dto/
    │   ├── create-ticket.dto.ts
    │   ├── filter-tickets-query.dto.ts
    │   └── update-ticket.dto.ts
    ├── guards/
    │   └── staff.guard.ts
    ├── ticket.interface.ts
    ├── tickets.controller.ts
    ├── tickets.module.ts
    └── tickets.service.ts
```

## Available scripts

```bash
npm run build       # Compile the project
npm run start:dev   # Run in watch mode
npm run start:prod  # Run compiled output from dist/
npm run format      # Format source files with Prettier
npm run deploy      # Deploy with NestJS CLI
```

## Notes

- Tickets are stored in memory, so data is lost when the process restarts.
- The staff guard is a simple header check intended for demonstration purposes only. For production use, replace it with a proper authentication mechanism.
- Test scripts are referenced in `package.json`; add Vitest test files under a `test/` or `src/**/*.spec.ts` layout as needed.
