# Blocklog

## Run AI agents in production.

Blocklog is building infrastructure for teams moving AI agents from prototypes to operational systems. Connect existing agents, understand execution, control consequential actions and investigate outcomes with independently verifiable evidence.

**Under active development.** Validate component availability, integration boundaries and deployment readiness before relying on Blocklog for consequential workloads.

### Start building

| Resource | Description |
| --- | --- |
| [Python SDK](https://github.com/blockloglabs/blocklog-python-sdk) | Instrument Python agents and integrate execution controls. |
| [TypeScript SDK](https://github.com/blockloglabs/blocklog-typescript-sdk) | Integrate JavaScript and TypeScript agent applications. |
| [Documentation](https://github.com/blockloglabs/blocklog-docs) | Explore concepts and integration guidance. |
| [Website](https://blocklogsecurity.com) | Learn about Blocklog. |

### From prototype to production

- **Execution and observability:** capture agent activity, tool calls and execution context.
- **Reliability:** investigate failures, retries and operational incidents.
- **Runtime control:** evaluate authorization and route actions for human approval. Actual enforcement depends on the integration boundary.
- **Evidence:** export signed execution records and verify supported cryptographic properties.
- **Context, evaluation and operations:** broader areas of the production-agent infrastructure roadmap; consult component documentation for current availability.

### Engineering principles

- Integrate with existing agent frameworks rather than requiring a rewrite.
- Make authorization and trust boundaries explicit.
- Distinguish submitted actions from completed external outcomes.
- Treat cryptographic integrity as evidence of signed claims, not proof that every real-world claim is true.
- Prefer reproducible tests and documented limitations over unsupported guarantees.

### Get involved

Try the public SDKs, report reproducible issues in the relevant repository, or propose improvements to documentation and integrations. Never include credentials or customer data in public issues.
