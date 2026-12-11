# ADR 0002: All bank data goes through an MCP tool layer

- Status: Accepted
- Date: 2026-12-11

## Context
The agent needs card transactions, customer records and merchant data. Giving a model direct database access is hard to control and hard to audit.

## Decision
The agent reaches bank data only through MCP tools. In v1 every tool is read-only and returns only the fields the case needs.

## Consequences
- One place to control access, mask data and log calls.
- Swapping a data source means changing a tool, not the agent.
- Some extra work to build and maintain the tools.
