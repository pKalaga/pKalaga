# Prashanth Kalaga

Senior Software Engineer | Platform Engineering & AI Systems

Hyderabad, India

[LinkedIn](https://www.linkedin.com/in/prashanth-kalaga-8b046636/) · [GitHub](https://github.com/pKalaga)

## Experience

### Microsoft India

*Senior Software Engineer - SharePoint & Microsoft Lists* · Hyderabad, India · Feb 2018 – Present

#### AI Product Engineering

*Tools:* SharePoint Copilot, Model Context Protocol (MCP), programmatic tool calling, hybrid retrieval

- Shipped **SharePoint MCP tools** and built reusable capabilities across Copilot and MCP for list attachments, view formatting, and form authoring.
- Built list generation and Q&A in Lists Copilot. Answers cited source rows and used only records the user could access.

#### AI Developer Productivity

*Tools:* Coding-agent harnesses, lint and pre-commit checks, pre-push review

- Moved lint checks, repository guidance, and review before the push so coding agents could fix issues before opening a pull request.

#### List Item Attachments

*Tools:* Shared data services, batched REST reads

- Increased the number of list items whose attachments could be fetched in one call by batching reads. Built a shared service for existing upload workflows and new list features.
- Enabled agents to answer questions from attachments and link to source files. Users could approve saving generated files to a list item.

#### Forms for Lists · 2023 – 2024

*Tools:* React, TypeScript, C#, .NET Core, SharePoint sharing, Outlook and Teams notifications

- Led the design and launch of Forms for Lists. Designed a respondent role that let users submit and edit their own responses without broader list access.
- Linked responses to their source forms and notified form owners through Outlook and Teams.

#### Engineering Practices

*Tools:* Modular UI, Webpack, performance telemetry, Kusto

- *Page-load optimization:* Helped the team reduce slow Lists renders. Split formatting, calendar, and Kanban code into separate bundles, measured the effect on load time, and fetched optional code without blocking startup.
- *Evals and testing:* Found inconsistent tool inputs across prompt phrasings for attachment Q&A, formatting, and form authoring. Used the findings to refine prompts, error messages, and runtime behavior. Added TypeScript/C# parity tests for attachment retrieval.
- *API versioning:* Designed versioned REST and event APIs with throttling and tenant quotas. Led contract reviews with partner teams.
- *Observability:* Diagnosed production failures and latency regressions. Added telemetry that distinguished failed attachment requests from missing optional file details.

#### Mentoring

- Coached engineers on system design, reliability, and incident response.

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

- **Platform and cloud:** Distributed systems, REST APIs, event-driven processing, Google Cloud, BigQuery, Kafka, RabbitMQ, MongoDB, Redis.
- **Languages and frameworks:** TypeScript, JavaScript, Python, C#, Java, SQL, React, .NET Core, Node.js.
- **Applied AI and developer tooling:** MCP, agent tool calling, hybrid retrieval, LLM evals, lint and pre-commit checks, pre-push review, repository-specific agent skills.

## Education

### Birla Institute of Technology and Science, Pilani

Goa, India · 2008 – 2012

M.Sc. (Technology) in Information Systems (B.E. equivalent); CGPA: 7.96 / 10.0

*Selected coursework:* Distributed Systems, Computer Networking.
