# 5.1. Design Principles
The design of the MCP facade is guided by the design goals defined in Section 3, with particular emphasis on non-intrusive integration and strict adherence to the Model Context Protocol. The facade is implemented as a standalone service that exposes a small, fixed set of MCP tools corresponding to selected dataspace capabilities. No assumptions are made about the internal architecture of the dataspace platform beyond the availability of public HTTP APIs.

The facade acts solely as a translation layer between MCP tool invocations and dataspace API calls. It does not embed dataspace-specific business logic, nor does it attempt to replicate or replace existing dataspace workflows. This design ensures that the integration remains modular, maintainable, and extensible.

# 5.2. MCP Server Implementation
The MCP facade implements the standard MCP interaction model using a JSON-RPC–based protocol over a stdio transport. This approach enables seamless integration with existing MCP-compatible LLM clients without requiring network-level configuration or service discovery mechanisms.

Upon initialization, the server advertises its supported tools and their associated input schemas. Tool invocation requests received from the MCP client are dispatched to dedicated handlers, which are responsible for validating inputs, invoking the appropriate dataspace APIs, and formatting responses according to MCP specifications.

Configuration parameters, such as the base URL of the dataspace provider, are externalized via environment variables to support flexible deployment and reproducibility.

# 5.3. Exposed MCP Tools
The prototype exposes three MCP tools that collectively enable dataset discovery and data service invocation:

## Dataset Listing (```list_datasets```).
This tool enables MCP clients to discover available datasets registered in the dataspace catalog. Internally, it queries the catalog API and aggregates dataset metadata across catalogs. The response is intentionally simplified to include only essential attributes, such as dataset identifiers, titles, and descriptions, facilitating LLM-driven selection.

## Dataset Metadata Retrieval (```get_dataset_metadata```).
This tool retrieves detailed metadata for a selected dataset, including information about associated data services. The response exposes relevant descriptive attributes and endpoint information required for subsequent data access operations.

## Data Service Query (```query_data_service```).
This tool enables the invocation of a data service associated with a dataset. The tool maps structured input parameters to HTTP query parameters and invokes the data service endpoint specified in the dataset metadata. The returned data is relayed to the MCP client in a structured format without further transformation.

***

Together, these tools provide a minimal yet functional interaction surface for evaluating MCP-based access to dataspace resources.

# 5.3. Mapping MCP to Dataspace APIs
Each MCP tool is mapped to one or more public HTTP API endpoints exposed by the dataspace platform. The mapping logic is implemented explicitly within the facade, ensuring transparency and traceability between MCP invocations and backend interactions.

Catalog-related tools rely exclusively on the dataspace’s catalog APIs, while data access operations invoke the HTTP endpoints registered in data service metadata. This mapping approach preserves the semantics of the dataspace APIs while presenting them through a uniform MCP interface tailored to LLM consumption.

# 5.4. Scope Limitations
Consistent with the design goals of this proof of concept, the implementation deliberately omits several core dataspace features. The facade does not perform authentication, contract negotiation, policy evaluation, or transfer coordination. These aspects are assumed to be handled by the dataspace platform in a complete deployment and are deferred to future work.
The current implementation is therefore not intended as a production-ready access layer, but as an exploratory artifact to assess the feasibility of MCP-based interaction with dataspace infrastructures.