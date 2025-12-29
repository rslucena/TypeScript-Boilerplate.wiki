# Architecture Decision Records (ADRs)

This document records the architectural decisions made for the project, providing context on "why" certain technologies or patterns were chosen.

## ADR-001: Runtime Environment
- **Status**: Accepted
- **Decision**: Use **Bun** instead of Node.js.
- **Context**: We needed a high-performance runtime that simplifies the toolchain.
- **Consequences**:
    - ✅ **Pros**: Faster startup, built-in test runner, built-in package manager (no need for npm/yarn), TypeScript support out of the box.
    - ⚠️ **Cons**: Some Node.js APIs might have partial compatibility (though improving daily).

## ADR-002: ORM (Object-Relational Mapping)
- **Status**: Accepted
- **Decision**: Use **Drizzle ORM**.
- **Context**: Validation of TypeORM (legacy/heavy) vs Prisma (slow cold start) vs Drizzle.
- **Consequences**:
    - ✅ **Pros**: Lightweight, "If you know SQL, you know Drizzle", excellent type safety, no runtime overhead.
    - ⚠️ **Cons**: Manual migration management is slightly more verbose than Prisma's auto-migrate-dev.

## ADR-003: Web Framework
- **Status**: Accepted
- **Decision**: Use **Fastify**.
- **Context**: Express is unmaintained/slow. NestJS is too opinionated/heavy for this micro-service goal.
- **Consequences**:
    - ✅ **Pros**: Highest performance in Node ecosystem, schema-based validation fits perfectly with Zod, great plugin ecosystem.
    - ⚠️ **Cons**: Learning curve for hooks/plugins if coming from Express.

## ADR-004: Validation Library
- **Status**: Accepted
- **Decision**: Use **Zod**.
- **Context**: Need runtime validation that infers static TypeScript types.
- **Consequences**:
    - ✅ **Pros**: Shared types for frontend/backend, declarative API, integrated with Drizzle-Zod.
