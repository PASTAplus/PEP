# PEP-28: Model Context Protocol (MCP) Server for the PASTA+ REST API

- Author(s): Colin Smith
- Contact: colin.smith@wisc.edu
- Status: Draft
- Type: Application
- Created: 2026-10-13
- Reviewed:
- Final:

## Introduction

This proposal explores exposing the PASTA+ REST API through a Model Context Protocol (MCP) server. This draft focuses on the core MCP concept and the problems it might address at EDI, leaving architecture, hosting, and security details open to work through together.

## Issue Statement

Most people interact with PASTA+ by clicking through the EDI Data Portal to search for packages, inspect EML metadata, and locate data files one dataset at a time. Programmatic users can query Solr and parse EML directly, but one-off scripts take time to write and are easy to break across heterogeneous packages.

Beyond discovery and reading metadata, PASTA+ exposes many API calls that have to be chained together for data curation and publishing tasks (evaluating packages, reading quality reports, managing identifiers, uploading or updating revisions). Researchers, data managers, and curators often only come back to these repository operations infrequently, so keeping the endpoints, parameters, and order of operations in your head is hard.

More users are turning to AI assistants and coding agents to help with both discovery and multi-step workflows. While PASTA+ has [human-readable REST API documentation](https://pastaplus-core.readthedocs.io/en/latest/doc_tree/pasta_api/index.html), there is no machine-discoverable interface that lets AI clients inspect available operations and invoke them directly without parsing web docs and wiring up raw HTTP calls from scratch.

## Proposed Solution

We propose exploring an MCP server that sits in front of the PASTA+ REST API as a standard interface for AI clients.

MCP is an open protocol (based on JSON-RPC) that connects AI applications to external services. An AI host (such as a desktop assistant, IDE, or scripted agent) runs an MCP client that talks to an MCP server over a standard transport (typically local stdio or HTTP). The server exposes three primitives:

- Tools: callable actions with structured inputs and outputs. For PASTA+, tools could wrap REST calls for both discovery (searching packages, reading metadata or quality reports) and curation or publishing workflows (evaluating a package, creating or updating revisions).
- Resources: read-only, URI-addressable context that a client or user can load directly. This fits static reference material (such as an EML schema or repository guidelines) as well as parameterized URI templates for package-specific artifacts (like an EML document or quality report), though client support for templates varies and fetching package data on demand often works better as a tool.
- Prompts: reusable workflow templates that guide a user and model through multi-step tasks, such as walking an infrequent publisher through checking EML, running an evaluation, and submitting a package.

An MCP server would build on top of the existing PASTA+ REST API rather than changing PASTA+ core services. How it should be shaped, hosted, authenticated, scoped, and maintained is still open and should be settled through discussion before committing to an implementation.

## Open issue(s)

1. Tool granularity (endpoint mirror vs. task-oriented workflows): Should the server expose a 1:1 mirror of PASTA+ REST endpoints, or a smaller, curated set of task-oriented tools that bundle common multi-step sequences (like evaluating a package and returning its quality report)? Mirroring every endpoint bloats model context and leaves orchestration to the agent, while task-oriented tools are more opinionated and add workflow logic to maintain.
2. Local vs. hosted server: Should EDI run a hosted remote MCP server, provide a lightweight server users run locally, or support both? A hosted server avoids local setup for users and gives EDI central control over updates and traffic, but adds another public service to operate and secure. A local server keeps infrastructure overhead low and works easily with local files during curation, but shifts installation, versioning, and troubleshooting onto users.
3. Authentication and authorization: How should MCP requests authenticate with IAM, for example using user API keys ([PEP-15](./pep-15.md)), and how does this fit with the human access level in [PEP-27](./pep-27.md)?
4. Load, rate limiting, and bot traffic: AI agents can issue bursts of requests quickly. What limits or request identification would we need so legitimate MCP traffic does not strain PASTA+ or look like scraper traffic?
5. Read vs. write scope and guardrails: Curation and publishing workflows are a big part of the value here, but write operations carry higher risk than read-only search and metadata calls. Which operations make sense to expose first, and what safeguards (like staging-only defaults or explicit user confirmation) should be required for mutating calls?
6. Alternatives to MCP: MCP has become the standard integration protocol across major AI assistants, IDEs, and agent frameworks, so supporting it gives PASTA+ broad client compatibility without building tool-specific integrations. Even so, it is worth weighing whether that justifies maintaining an MCP server alongside (or instead of) lighter options like publishing an OpenAPI spec for PASTA+ or relying on existing Python and R clients.

## References

- [PASTA+ Core REST API Documentation](https://pastaplus-core.readthedocs.io/en/latest/doc_tree/pasta_api/index.html)
- [PASTA+ Data Package Manager API Documentation](https://pastaplus-core.readthedocs.io/en/latest/doc_tree/pasta_api/data_package_manager_api.html)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [Ecological Metadata Language (EML) Specification](https://eml.ecoinformatics.org/)
- [PEP-15: Authentication with API Keys](./pep-15.md)
- [PEP-27: A "Human" Access Level for use in Authorization](./pep-27.md)

## Rejection
