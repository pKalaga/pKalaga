# Prashanth Kalaga

Senior Software Engineer | Platform Engineering & AI Systems

Hyderabad, India

[prashanth.kalaga@gmail.com](mailto:prashanth.kalaga@gmail.com) · [+91-8977129242](tel:+918977129242) · [LinkedIn](https://www.linkedin.com/in/prashanth-kalaga) · [GitHub](https://github.com/pKalaga)

## Experience

### Microsoft India

*Senior Software Engineer - SharePoint & Microsoft Lists* · Hyderabad, India · Feb 2018 – Present

*Joined as Software Engineer II; promoted in 2021 and 2024.*

#### AI Product Engineering

*Tools:* SharePoint Copilot, Model Context Protocol (MCP), shared agent tool framework, TypeScript, Zod, programmatic tool calling, hybrid retrieval, coding-agent harnesses

- Shipped **SharePoint MCP tools** with TypeScript contracts and Zod input schemas, and built reusable capabilities across Copilot and MCP for list attachments, view formatting, and form authoring.
- Built list generation and Q&A in Lists Copilot. Answers cited source rows and used only records the user could access.
- Moved lint checks, repository guidance, and pre-push review earlier in the workflow so coding agents fix issues before opening a pull request.

#### List Item Attachments

*Tools:* Shared data services, batched REST reads

- Raised the attachment retrieval limit from **20 to 100 list items per tool call** by batching reads. Built a shared service for existing upload workflows and new list features.
- Enabled agents to answer questions from attachments and link to source files. Users could approve saving generated files to a list item.

#### Forms for Lists · 2023 – 2024

*Tools:* React, TypeScript, C#, .NET Core, SharePoint sharing, Outlook and Teams notifications

- Led the design and launch of Forms for Lists, serving **20M monthly active users**. Designed a respondent role that let users submit and edit their own responses without broader list access.
- Linked responses to their source forms and notified form owners through Outlook and Teams. Another team extended the feature for document-linked forms.

#### Engineering Practices

*Tools:* Code-split modular UI, Webpack, progressive app bootstrapping, scoped dependency injection, Azure Data Explorer (KQL), service telemetry & alerting

- *Page-load optimization:* Helped the team cut P95 Lists render time from **4.5s to under 2s**. Migrated formatting, calendar, and Kanban views to lazy-loaded modular bundles with before-and-after load checks, and preloaded formatter and command-bar bundles without blocking startup.
- *Evals and testing:* Built Python and TypeScript eval harnesses to catch inconsistent tool inputs across prompt phrasings for attachment Q&A, formatting, and form authoring, refining prompts, error messages, and runtime behavior. Added TypeScript/C# parity tests for attachment retrieval.
- *API versioning:* Designed versioned REST and event APIs with throttling and tenant quotas. Led contract reviews with partner teams.
- *Observability:* Diagnosed production failures and latency regressions. Added attachment-read telemetry that distinguished failed requests from missing optional file details.
- *Mentoring:* Coached engineers on system design, reliability, and incident response.

### Blue Yonder (formerly JDA Software)

*Software Engineer - Retail.me* · Hyderabad, India · Nov 2017 – Feb 2018

*Tools:* Google Cloud, BigQuery, Python, SQL

- Profiled queries and added service alerts for retail inventory planning workloads.

### Celigo

*Software Development Engineer - Integrator.io* · Hyderabad, India · Jan 2015 – Oct 2017

*Tools:* Node.js, MongoDB, Kafka, RabbitMQ, Redis

- Designed a sync engine processing **millions of records daily**. Separated ingestion, transformation, and delivery so they could run independently.
- Implemented idempotency and ordering for event processing, with retries, circuit breakers, and dead-letter queues for downstream failures.
- Built integrations for Salesforce, NetSuite, and Zendesk, handling API authentication and mapping records across different data models.
- Coordinated concurrent workers to slow ingestion under load and recover from interrupted work.

### Oracle India

*Member of Technical Staff - Unified Inventory Management* · Hyderabad, India · Jun 2012 – Dec 2014

*Tools:* Java, Oracle WebLogic, SQL

- Built inventory services with relational data models and transactional consistency.
- Designed versioned APIs and reusable plugins for third-party network equipment.

#### Software Engineering Internship · Jul – Dec 2011

*Tools:* Integration testing, deployment automation

- Cut a multi-hour manual deployment process to minutes by automating deployments and adding integration tests.

## Technical Skills

- **Platform and cloud:** Distributed systems, REST APIs, event-driven processing, Google Cloud, BigQuery, Azure Data Explorer (KQL), Kafka, RabbitMQ, MongoDB, Redis.
- **Languages and frameworks:** TypeScript, JavaScript, Python, C#, Java, SQL, React, .NET Core, Node.js.
- **Applied AI and developer tooling:** MCP, Zod, agent tool calling, hybrid retrieval, LLM evals, lint and pre-commit checks, pre-push review, repository-specific agent skills.

## Education

### Birla Institute of Technology and Science, Pilani

Goa, India · 2008 – 2012

M.Sc. (Technology) in Information Systems (B.E. equivalent); CGPA: 7.96 / 10.0

*Selected coursework:* Distributed Systems, Computer Networking.
