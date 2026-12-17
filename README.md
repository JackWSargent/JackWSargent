# Jack Sargent

**Senior Full-Stack Engineer | Applied AI & Backend Systems**

Connecticut, United States · [LinkedIn](https://www.linkedin.com/in/sargentjack/)

Founding engineer with a backend focus and hands-on full-stack experience. Builds web applications and custom AI agents, with recent work spanning a job platform, retrieval-augmented generation (RAG), and a Rust framework for running and evaluating agents.

## Currently Working On

### Work Odyssey — AI Hiring & Candidate Evaluation Platform
Expanding the Work Odyssey platform (Next.js, React, tRPC, Prisma, PostgreSQL, Vercel AI SDK, Terraform, and AWS) with a focus on AI evaluation quality, observability, and billing.

- **Candidate scoring & benchmarking**: Weighted job rubrics, multi-category AI candidate scoring, prompt hardening and prefix caching, and evaluation benchmarks comparing models, accuracy, and token costs
- **Platform & infrastructure**: Employer dashboard and multi-step TipTap job editor, Stripe prepaid AI credits and metered usage, OpenTelemetry tracing to Honeycomb, and Terraform-managed AWS Lambda/SQS workers

### Ophereon — Rust AI Agent Runtime & Orchestration Framework
Orchestrates servers and serverless containers for AI agent tasks in Rust (Axum HTTP/SSE/WebSocket), built for commercial development and production.

- **Agent runtime & orchestration**: Multi-provider inference and routing (Anthropic, OpenAI, Gemini, OpenRouter, Vercel AI Gateway, Ollama/vLLM), pluggable decision models for routing, guardrails, prompt-injection safeguards, and loop control; tool and context selection; 7-level hierarchical budgets; durable checkpointed runs; distributed workers; MCP and sandboxed tools; human-in-the-loop approvals and live steering; file validation for agent inputs; OpenTelemetry observability
- **Telemetry & console**: Real-time pipeline for local harnesses (Claude, Codex, Cursor, Antigravity, and others) and a stakeholder web UI; interactive agent architecture diagrams; prompts, providers, models, and parameters in one place
- **Evals & benchmarking**: Prompt × model benchmarking (`ophereon-eval`) for latency, quality, and cost; trajectory replay; markdown skills for agent configs and research benchmarks; React/Vite console with agent console, workflow studio, and eval dashboard
- **Infrastructure & deployment**: Redis, Memcached, and Valkey caching; event-driven queues (AWS SQS or pub/sub); storage on Amazon S3, EFS, and EBS; cloud, VPS, on-premises, local, and mobile deployment with Terraform or OpenTofu (with or without Docker for low baseline memory). AWS integrations are in place, with Azure and Google Cloud integrations underway
- **Mobile & serverless**: Kotlin / Jetpack Compose Android companion streaming SSE with HITL approvals; Terraform-managed AWS Lambda with cold-start testing

## Experience

### Work Odyssey — Founding Engineer
**April 2025 – Present** · Remote · Fargo, ND

- Develop a jobs platform with Next.js, React, tRPC, PostgreSQL, and Prisma, featuring a document editor, RAG, LLM file parsing, and integrations with multiple AI model providers.
- Secure user access and data with WorkOS single sign-on, role-based permissions, rate limiting, input and file validation (magic bytes and regex), and encrypted storage.
- Automate webhook handling and document processing with AWS Lambda, SQS, Secrets Manager, and module-preloaded Docker images, including PDF generation in Puppeteer containers.
- Standardize backend error handling across Prisma, tRPC, and multiple runtimes (Node.js, Bun, and Deno); enforce application-level data rules with Prisma extensions and verify key workflows with Vitest and end-to-end tests.
- Integrate Stripe for payments and connect the platform to AI models through AWS Bedrock, Google Vertex AI, and OpenRouter.

### Realift — Co-Founder & Full-Stack Software Engineer
**October 2021 – Present** · Self-employed · Remote · Atlanta, GA

- Architect web and mobile applications from scratch with React, React Native, Next.js, Node.js, and Rust.
- Design authentication, database schemas, user interfaces, and analytics. Store anonymous user data in DynamoDB and connect to VPC resources through AWS Lambda.
- Run machine learning models in Python and handle application and API requests in Node.js and API Gateway.

### Capgemini — Site Reliability Engineer
**June 2021 – January 2022** · Malvern, PA

- Improved reliability and observability across several projects for a mutual fund client and helped teammates troubleshoot complex issues. Earned the Java SE Programmer I certification during this role.

### The React Guys — Full-Stack Software Engineer
**January 2020 – February 2021** · Charleston, SC

- Led up to six developers and participated in Scrum sprint planning in Jira.
- Defined the GraphQL schema (for a social app spanning stock trading, real estate, and careers) and built authentication and data services with AWS Amplify, Cognito, AppSync, DynamoDB, and Node.js.
- Implemented Redux for shared application state, wrote Lambda functions, and connected Stripe, Twilio, and a Discord bot.

## Technical Skills

- **Languages:** TypeScript, JavaScript, Python, Rust, Java, C, Lua
- **Applied AI:** Agent orchestration, MCP, RAG, model evaluation, vector databases, Neo4j, FalkorDB, Graphiti
- **Frontend & mobile:** React, Next.js, React Native, Angular, Vite, Tailwind CSS, shadcn/ui, Redux, Material UI
- **Backend & data:** Node.js, tRPC, GraphQL, Prisma, FastAPI, Flask, Django, PostgreSQL, MySQL, DynamoDB, MongoDB, Supabase, Neon
- **Cloud & tooling:** AWS (Lambda, SQS, S3, Cognito, AppSync, CDK), Google Cloud, Terraform, OpenTofu, Docker, Git
- **Testing:** Vitest, Jest, Jasmine, end-to-end testing

## Education & Certifications

- **Cloud Practitioner Certificate**, Amazon Web Services — April 2024
- **Java SE Programmer I Certificate**, Oracle — August 2021
- **Web Development Track Certificate**, Bloc / Thinkful — June 2019 (JavaScript, Node.js, PostgreSQL, Firebase, SendGrid, and Bootstrap)

