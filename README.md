# Rael Ribeiro

**Backend & Full-Stack Developer** · Brazil · Open to remote roles and international collaboration

I build APIs, web applications, and integrations for workflows such as checkout, interview scheduling, and data review. My recent portfolio work covers how systems behave when a request is retried, two orders compete for the same stock, or a report contains a plausible but incorrect result.

[LinkedIn](https://www.linkedin.com/in/filipe-rael) · [Selected projects](#selected-projects) · [Technical stack](#technical-stack)

## Selected projects

| Project | What it demonstrates |
| --- | --- |
| [Rota Clara](https://github.com/RaelRibeiro/rota-clara-market) | An Angular storefront with a Spring Boot API and PostgreSQL. Integration tests cover checkout, concurrent stock updates, and safe retries. [Storefront preview](https://github.com/RaelRibeiro/rota-clara-market/blob/main/docs/storefront.webp) |
| [AI Evaluation Desk](https://github.com/RaelRibeiro/ai-evaluation-desk) | A TypeScript and Fastify tool for recording evaluation scores, source evidence, and reviewer feedback. The [inventory case study](https://github.com/RaelRibeiro/ai-evaluation-desk/tree/main/case-studies/inventory) includes a tested Python reference, synthetic drafts, and Excel, Word, and PowerPoint reports. |
| [Event Ledger](https://github.com/RaelRibeiro/event-ledger) | A Rust and SQLite ingestion service that writes each event and its outbox record in one transaction. The [retry race lab](https://github.com/RaelRibeiro/event-ledger/tree/main/labs/outbox-race) reproduces a concurrency failure and verifies the fix. |
| [Entrevista+](https://github.com/RaelRibeiro/EntrevistaMais) | Interview scheduling for organizational psychologists, with a Next.js web app, a native Kotlin Android app, and Firebase for authentication and real-time data. |

## Technical stack

| Area | Tools used in portfolio projects |
| --- | --- |
| Languages | TypeScript, JavaScript, Java, Python, PHP, Rust, C#, Kotlin, SQL |
| Frontend and mobile | Angular, React, Next.js, HTML, CSS, Jetpack Compose |
| Backend | Spring Boot, Node.js, Fastify, FastAPI, Laravel, Symfony Console, Axum, Tokio, ASP.NET Core |
| Data | PostgreSQL, MySQL, SQLite, Redis, Firebase |
| Integrations and reporting | REST, GraphQL, SOAP, ERP CSV imports, Excel and Word exports |
| Testing and delivery | Git, GitHub Actions, API contract tests, database integration tests, and reproducible concurrency tests |

## More backend and integration work

- [Stock Reconciliation](https://github.com/RaelRibeiro/stock-reconciliation) uses Laravel and Symfony Console to compare ERP stock with warehouse counts. CI runs the same reconciliation checks on SQLite and MySQL.
- [Order Intake Relay](https://github.com/RaelRibeiro/order-intake-relay) imports orders atomically from CSV, exposes REST and GraphQL, and uses Redis for import rate limiting. Its AWS Lambda, SQS, DynamoDB, and SNS adapters are tested with local fixtures.
- [Carrier Quote Bridge](https://github.com/RaelRibeiro/carrier-quote-bridge) translates REST shipping requests into SOAP calls in ASP.NET Core, with tests for XML validation and upstream errors.

## Education and languages

- **Software Engineering** · Bachelor’s degree in progress at Estácio
- **Portuguese** · Native | **English** · B2
