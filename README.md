# Jack Sargent
## Senior Full Stack Engineer
## [LinkedIn](https://www.linkedin.com/in/sargentjack/)

## Currently Working On

### Work Odyssey — AI Hiring & Candidate Evaluation Platform
Expanding the Work Odyssey platform (Next.js, React, tRPC, Prisma, PostgreSQL, Vercel AI SDK, Terraform, and AWS) with a focus on AI evaluation quality, observability, and billing.

- **Candidate scoring & benchmarking**: Weighted job rubrics, multi-category AI candidate scoring, prompt hardening and prefix caching, and evaluation benchmarks comparing models, accuracy, and token costs
- **Platform & infrastructure**: Employer dashboard and multi-step TipTap job editor, Stripe prepaid AI credits and metered usage, OpenTelemetry tracing to Honeycomb, and Terraform-managed AWS Lambda/SQS workers

### Ophereon — Rust AI Agent Runtime & Orchestration Framework
Orchestrates servers and serverless containers for AI agent tasks in Rust (Axum HTTP/SSE/WebSocket), built for commercial development and production.

- **Agent runtime & orchestration**: Multi-provider inference and routing (Anthropic, OpenAI, Gemini, OpenRouter, Vercel AI Gateway, Ollama/vLLM), pluggable decision models for routing, guardrails, prompt-injection protection, and loop control; tool and context selection; 7-level hierarchical budgets; durable checkpointed runs; distributed workers; MCP and sandboxed tools; human-in-the-loop approvals and live steering; file validation for agent inputs; OpenTelemetry observability
- **Telemetry & console**: Real-time pipeline for local harnesses (Claude, Codex, Cursor, Antigravity, and others) and a stakeholder web UI; interactive agent architecture diagrams; prompts, providers, models, and parameters in one place
- **Evals & benchmarking**: Prompt × model benchmarking (`ophereon-eval`) for latency, quality, and cost; trajectory replay; markdown skills for agent configs and research benchmarks; React/Vite console with agent console, workflow studio, and eval dashboard
- **Infrastructure & deployment**: Redis, Memcache, and Valkey; AWS SQS or pub/sub; S3, EFS, and EBS; Terraform or OpenTofu with optional Docker for low baseline memory; cloud, VPS, on-premises, local, and mobile; AWS with Azure and GCP in progress
- **Mobile & serverless**: Kotlin / Jetpack Compose Android companion streaming SSE with HITL approvals; Terraform-managed AWS Lambda with cold-start testing

## Experience

### Founding Engineer — Work Odyssey
**April 2025 – Present** · Fargo, ND (Remote)

Building a jobs platform with Next.js, React, tRPC, Postgres, Prisma, and AWS, using Claude, ChatGPT, and other model series.

- Document editor, RAG, AI integrations, LLM file parsing, and custom file validation (magic bytes, regex, and text sent to the model)
- SSO with WorkOS, role-based access control, rate limiting, and encrypted storage
- Serverless deployments on Lambda, with SQS, Secrets Manager, and Docker images that preload modules
- Puppeteer containers on Lambda for PDF export
- Multi-layer architecture and centralized error handling across the ORM, tRPC, and runtime (Node.js, Bun, and Deno)
- ORM extensions that enforce data constraints in the application before writes reach the database
- Stripe payments, Vitest, end-to-end tests, and webhook processing with a local ngrok setup

### Co-Founder / Full-Stack Software Engineer — Realift
**October 2021 – Present** · Atlanta, GA (Remote)

Architected and shipped multiple products from scratch with React, React Native, Next.js, Python, AWS, Rust, and Node.js. Work spans authentication, database design, UI, analytics, and mobile apps.

- DynamoDB for anonymous user data, with Lambda as a gateway into VPC resources
- Node.js and API Gateway for page and API traffic
- Python services that run machine learning models

### Site Reliability Engineer — Capgemini
**June 2021 – January 2022** · Malvern, PA

Worked on a team at a mutual fund company, improving reliability and observability across several projects and helping teammates resolve complex issues. Earned the Java SE Programmer I certification during this role.

### Full-Stack Software Engineer — The React Guys
**January 2020 – February 2021** · Charleston, SC

Led a team of up to six developers using Scrum, including sprint planning in Jira.

- Authentication and data with Node.js, AWS Amplify, Cognito, AppSync, DynamoDB, and GraphQL
- GraphQL schema for a social app around stock trading, real estate, and careers
- Lambda functions, Stripe, a Discord bot server, and Twilio
- Redux for global state across key services

## Education

**Web Development Track Certificate** — Bloc / Thinkful · December 2018 – June 2019  
JavaScript, Node.js, PostgreSQL, Firebase, SendGrid, and Bootstrap.

**Java SE Programmer I** — Oracle · August 2021

**AWS Cloud Practitioner** — Amazon Web Services · April 2024

**Some College at University of Phoenix**
# JackWSargent
