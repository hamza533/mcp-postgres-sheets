# Case study: MCP Server for PostgreSQL & Google Sheets

**An open-source Model Context Protocol server that lets Claude, ChatGPT and Cursor answer questions from a company's database and spreadsheets, without the power to change or leak data.**

Open source (MIT) · designed and built by Hamza Alam Khan · [README](../README.md) · [Evaluation](../eval/results.md) · [Decisions](DECISIONS.md)

## The problem

Teams want to ask an AI assistant "who were our top customers last quarter?" about their own data, but won't hand it database credentials: one bad query or a prompt injection could change data, read tables it shouldn't, or overload the database.

## What I built

An MCP server with 8 tools for PostgreSQL and Google Sheets. It runs locally over stdio, or as a stateless HTTPS service behind the company's own identity provider (Entra ID, Okta, Auth0, Keycloak). It is read-only by default, and every tool call, including rejected ones, writes one JSON audit line with the caller, tool, redacted arguments, duration and outcome. A Next.js docs site documents every tool from the server's own tool list.

## Key decisions

- **Five independent safety layers**: OAuth scopes, allow-lists, a SQL check, read-only transactions with timeouts and row caps, and a read-only database role. The database role alone prevents any write; the others limit what can be read and how much.
- **A real SQL parser (sqlglot) instead of regex**, because only a parser can tell a single SELECT from multi-statements, data-modifying CTEs or `SELECT INTO`.
- **Write tools are not registered in read-only mode**, so the AI never sees them, rather than seeing them and being refused.
- **OAuth 2.1 resource server**, as the MCP authorization spec requires, validated against the identity provider's JWKS.
- **No ORM**: the server owns no tables; psycopg 3 with server-side cursors enforces the row cap.

## Challenges

- **Bypass techniques**: comment injection, CTE tricks, unsafe functions such as `pg_sleep` and `dblink`, catalog access and runaway queries each became a test case in the safety suite.
- **Testing remote mode without a cloud account**: a Keycloak container in Docker Compose issues real tokens for the end-to-end checks.
- **Keeping the security scan green**: the Docker build now always reinstalls Debian security updates instead of reusing a cached layer.

## Results

- 73/73 attack and misuse attempts blocked in the CI safety suite
- Published: 0.1.0 on [PyPI](https://pypi.org/project/mcp-postgres-sheets/), in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hamza533/mcp-postgres-sheets) and as a container image on GHCR
- 236 pytest tests (unit, real Postgres, MCP protocol, stdio, HTTP with OAuth) and 18 Playwright tests
- Remote mode verified end to end with a real identity provider: 13/13 checks
- Latency p50/p95: 26/30 ms for the slowest tool, 12/15 ms for a top-5-revenue join

## Stack

Python 3.12, official MCP SDK (FastMCP), psycopg 3, sqlglot, Google Sheets API, Pydantic v2, PyJWT, Docker, GitHub Actions (CI, CodeQL, Trivy, trusted publishing), Azure Container Apps with Key Vault and managed identity (Bicep), Next.js and shadcn/ui for the docs site.

## How it's delivered

Install with one command (`uvx mcp-postgres-sheets`) and add it to Claude, Cursor or ChatGPT. Runs locally over stdio for a single user, or as a stateless HTTPS service behind the company's identity provider (Entra ID, Okta, Auth0, Keycloak). Ships as a Docker image with CI that runs CodeQL and Trivy security scans; the Azure profile (Bicep) runs on Container Apps with Key Vault and managed identity.
