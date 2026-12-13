# Prashanth Kalaga

**Senior Software Engineer at Microsoft** · Platform Engineering & Applied AI · Hyderabad, India

I build tools that let AI agents work with enterprise data without bypassing user permissions. I also work on the systems those tools depend on: web performance, API design, and reliable data processing.

[Portfolio & engineering notes](https://pkalaga.github.io) · [Interactive resume](https://pkalaga.github.io/resume/) · [Resume downloads](resume/) · [LinkedIn](https://www.linkedin.com/in/prashanth-kalaga-8b046636/)

## Selected Engineering Work

- **SharePoint Copilot and MCP:** Shipped Model Context Protocol (MCP) tools and built reusable features for attachments, view formatting, and form authoring. Built list generation and Q&A, with answers grounded in records the user can access. Added an approval step before agents change attachments.
- **Microsoft Lists:** Led the design and launch of Forms for Lists, letting people submit and edit their own responses without broader list access. Helped the team speed up Lists by splitting optional code into separate bundles and loading it without blocking startup.
- **Distributed systems:** At Celigo, designed a sync engine that processes millions of records daily. Separated ingestion, transformation, and delivery so they could run independently, and handled duplicate events, retries, and downstream failures.
- **Developer tooling:** Moved lint checks and review earlier so coding agents can fix issues before opening a pull request. Built evaluation tooling for agent responses and tool execution.

## Open Source

| Project | Role / Contribution | Stack |
|---|---|---|
| [**bitrise-azure-devops-status**](https://github.com/pKalaga/bitrise-azure-devops-status) | Rewrote a Bash Bitrise step in Go. Added Entra ID OAuth for service principals, automated PR status checks, retries, secret masking, and 24 unit tests. | Go, Azure DevOps REST API, Entra ID OAuth |
| [**Fluent UI**](https://github.com/microsoft/fluentui) | Added a custom rendering API for `SwatchColorPicker` ([microsoft/fluentui#28064](https://github.com/microsoft/fluentui/pull/28064)) and fixed `Dropdown` keyboard navigation ([microsoft/fluentui#10866](https://github.com/microsoft/fluentui/pull/10866)). | TypeScript, React, ARIA |
| [**PnP List Formatting**](https://github.com/pnp/List-Formatting) | Built the HTML-to-Formatter Generator, which converts HTML and CSS snippets to SharePoint JSON formatters ([pnp/List-Formatting#263](https://github.com/pnp/List-Formatting/pull/263)). | TypeScript, web tooling |
| [**SharePoint developer docs**](https://github.com/SharePoint/sp-dev-docs) | Clarified image guidance for HTML Field Security ([SharePoint/sp-dev-docs#8872](https://github.com/SharePoint/sp-dev-docs/pull/8872)) and prerequisites for view-column formatting ([SharePoint/sp-dev-docs#8747](https://github.com/SharePoint/sp-dev-docs/pull/8747)). | Technical documentation |
