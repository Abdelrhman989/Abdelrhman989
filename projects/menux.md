# MenuX (Menuhat) · multi-tenant digital menu SaaS

**Role:** Freelance backend and DevOps · 2026
**Stack:** NestJS, PostgreSQL, TypeORM, Redis, BullMQ, Docker, Nginx, GitHub Actions
**Code:** private

## What I built
- NestJS API on PostgreSQL with migrations only and tenant isolation per business
- Rotating hashed refresh sessions, RBAC with permission guards, Arabic and English localization
- Redis and BullMQ, rate limiting, Helmet, AES-256-GCM encryption of stored secrets

## CI/CD
- GitHub Actions: lint, type check, unit and e2e tests, Docker build, dependency audit, secret scan
- Blue-green deployment behind Nginx with readiness checks and automatic rollback, for zero-downtime releases

**Live:** [menux.tech](https://www.menux.tech)
