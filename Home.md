# MCP Rainbow Facade Server

A Model Context Protocol (MCP) facade server that exposes Rainbow Dataspace catalog and data services to LLMs.

## Overview

This server implements MCP as an external facade over Rainbow, translating MCP tool invocations to Rainbow HTTP API calls. It enables LLMs to discover datasets and query data services registered in a Rainbow dataspace.

The goal of this prototype is to evaluate the feasibility of MCP-based discovery and invocation over dataspace catalogs, rather than to provide a full dataspace implementation.

## MCP Tools

| Tool | Description |
|------|-------------|
| `list_datasets` | Returns datasets available in the Rainbow catalog |
| `get_dataset_metadata` | Returns metadata for a dataset, including data services |
| `query_data_service` | Executes a query against a Rainbow data service |

## Data Service Assumption

For this proof of concept, datasets are associated with directly queryable HTTP-based data services. The `query_data_service` tool invokes the `endpointURL` registered in the data service metadata, passing query parameters as HTTP GET arguments.

This assumption allows focusing on MCP-based discovery and invocation patterns. The endpoint may return synthetic or mock data for evaluation purposes.

This is a deliberate simplification for early-stage evaluation. It does not invalidate the dataspace model; rather, it defers the integration of contract negotiation, transfer processes, and dataplane coordination to future work.

## Configuration

| Environment Variable | Description | Default |
|---------------------|-------------|---------|
| `RAINBOW_BASE_URL` | Rainbow provider HTTP API base URL | `http://localhost:1200` |

## Installation

```bash
npm install
```

## Usage

```bash
# Build
npm run build

# Run (stdio transport)
npm start

# Development mode
npm run dev
```

## Integration with LLM Clients

Configure your MCP-compatible LLM client to use this server via stdio transport:

```json
{
  "mcpServers": {
    "rainbow": {
      "command": "node",
      "args": ["path/to/mcp-rainbow-facade/dist/index.js"],
      "env": {
        "RAINBOW_BASE_URL": "http://localhost:1200"
      }
    }
  }
}
```

## Limitations and Future Work

This prototype is intentionally minimal and does not address the following aspects, which are planned for future iterations:

- **Authentication and SSI**: No Self-Sovereign Identity or credential-based access control
- **Contract negotiation**: No ODRL policy evaluation or agreement workflows
- **Policy enforcement**: No runtime policy checks on data access
- **Dataspace transfer processes**: No implementation of the Dataspace Protocol transfer flow
- **Dataplane integration**: No integration with Rainbow's dataplane coordination layer

These capabilities are core to a complete dataspace implementation and will be addressed in subsequent phases.

## License

GPL-3.0 — Universidad Politécnica de Madrid