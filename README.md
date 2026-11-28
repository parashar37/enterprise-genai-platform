# Enterprise GenAI Platform Architecture

A practical reference implementation for a secure, observable enterprise GenAI platform. It combines a model gateway, permission-aware RAG, LangGraph supervision, MCP tools, a FastAPI API, container deployment, and operational guidance.

The code is intentionally organized around explicit boundaries: users authenticate at the API, retrieval applies document ACLs in the data query, the supervisor routes to bounded specialists, and MCP exposes read-only tools. Provider-specific credentials and deployment services are configuration, not hard-coded application logic.

## Platform architecture

```mermaid
flowchart LR
  USER["Employee or business app"] --> API["FastAPI<br/>OIDC • scopes • request policy"]
  API --> GRAPH["LangGraph supervisor<br/>research • analytics • operations • action proposal"]
  GRAPH --> GATEWAY["LLM gateway<br/>model aliases • routing • fallback • usage"]
  GRAPH --> MCP["MCP tool boundary<br/>typed tools • OAuth • allowlists"]
  MCP --> RAG["RAG service<br/>embedding • hybrid retrieval • ACL filter"]
  RAG --> PG["PostgreSQL + pgvector<br/>tenant and principal grants"]
  MCP --> CATALOG["Enterprise service catalog<br/>read-only adapter"]
  GATEWAY --> MODELS["Approved model endpoints<br/>chat • routing • embeddings"]
  API -. traces • metrics .-> OTEL["OpenTelemetry<br/>redacted telemetry • token and cost metrics"]
  GRAPH -. traces • metrics .-> OTEL
  MCP -. traces • metrics .-> OTEL

  classDef actor fill:#F8FAFC,stroke:#64748B,color:#0F172A
  classDef platform fill:#EAF2FB,stroke:#3B6D9A,color:#16324F
  classDef data fill:#E9F7F2,stroke:#22866A,color:#123D32
  classDef ai fill:#F2EEFF,stroke:#7555B7,color:#30245B
  classDef controls fill:#FFF4E6,stroke:#C88422,color:#5C3B0A
  class USER actor
  class API,MCP platform
  class PG,CATALOG data
  class GRAPH,GATEWAY,MODELS,RAG ai
  class OTEL controls
  linkStyle default stroke:#64748B,stroke-width:1.2px
```

## Included capabilities

- **Enterprise LLM gateway:** route aliases for supervisor, chat, and embeddings; ordered fallback routes; secret references by environment variable; token and optional estimated-cost metrics.
- **RAG with document access controls:** PostgreSQL/pgvector schema, ingestion endpoint, tenant isolation, group/user ACLs, source citations, and query-time permission filters.
- **LangGraph supervisor:** routes requests to bounded research, analytics, operations, or action-proposal nodes. Agent state is not checkpointed, so bearer tokens are not persisted by this starter.
- **MCP integration:** authenticated Streamable HTTP server with read-only `search_knowledge`, `search_data_products`, and `get_service_health` tools. The service catalog adapter is allow-listed and uses a configured base URL rather than model-supplied URLs.
- **FastAPI service:** OIDC/JWKS bearer validation, scope checks, query and document-ingestion APIs, health endpoints, and request correlation IDs.
- **Observability and FinOps:** OpenTelemetry traces and metrics; model route, latency, token usage, and optional cost estimates are recorded without prompts, completions, document text, or credentials.
- **Cloud and container guidance:** Docker Compose for a local reference stack, plus deployment mappings for AWS and Azure.
- **Governance:** security policy, threat boundaries, architecture decision records, and architecture reference diagrams.

## Repository map

```text
src/enterprise_genai_platform/   FastAPI, gateway, RAG, LangGraph, MCP, integrations
migrations/                      PostgreSQL and pgvector schema
deploy/aws/                      AWS deployment mapping
deploy/azure/                    Azure deployment mapping
deploy/otel/                     OpenTelemetry Collector configuration
docs/architecture/               Platform diagram and six reference architectures
docs/adr/                        Architecture decision records
tests/                           Unit and API integration tests
.github/workflows/               Automated CI checks
```

## Local development

1. Copy `.env.example` to `.env` and configure the OIDC issuer, JWKS URL, API audience, MCP audience, and model routes. Put provider credentials only in the referenced environment variables.
2. Confirm the embedding model returns **1536 dimensions**, or update `EMBEDDING_DIMENSIONS` and the `VECTOR(1536)` column in `migrations/001_create_rag_chunks.sql` together.
3. Configure an identity provider to issue signed tokens for the API and MCP resource audiences. The query token needs `genai:query` and `genai:knowledge:read`; MCP catalog and service health tools also require `enterprise:catalog:read` and `enterprise:services:read`. If audiences differ, configure token exchange or an identity flow that issues a correctly scoped MCP token.
4. Start the containers with `docker compose up --build`.
5. Open `http://localhost:8000/docs` for the API schema. Document ingestion requires both `genai:documents:write` and `genai:acl:manage`.

For Python development outside Docker:

```bash
python -m venv .venv
# Activate the environment, then:
python -m pip install -e ".[dev]"
uvicorn enterprise_genai_platform.main:app --reload
```

Run the automated suite with `pytest`. Run style checks with `ruff check .` and `ruff format --check .`. GitHub Actions runs all three checks on pushes and pull requests.

### Example request

```bash
curl -X POST http://localhost:8000/v1/assistant/query \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"What is our approved data-retention policy?"}'
```

The access token must be issued for the API audience and carry the configured query scope. If MCP uses a distinct audience, configure an RFC 8693 token-exchange endpoint or an identity-provider flow that issues an MCP-scoped token.

## Deployment architecture

- [AWS deployment mapping](deploy/aws/README.md)
- [Azure deployment mapping](deploy/azure/README.md)
- [Platform implementation architecture](docs/architecture/enterprise-genai-platform.md)
- [Six architecture reference diagrams](docs/architecture/reference-diagrams/README.md)
- [Architecture decision records](docs/adr/)

## Security and operating limits

This repository demonstrates integration patterns; it is not a turnkey production service. The model routes and enterprise service catalog need real provider adapters, the identity provider must be configured to issue audience-appropriate tokens, and document parsing/classification must run in a trusted ingestion pipeline before chunks reach the ingestion API. Write-capable tools are deliberately excluded. Production rollout should add workload-specific abuse controls, quotas, data-retention policies, provider evaluations, disaster recovery, and security review.

For the implementation flow and trust boundaries, see [the platform architecture](docs/architecture/enterprise-genai-platform.md). For operating procedures, see [the operator notes](docs/operations/runbook.md).

## Reference documentation

- [LangGraph graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [MCP Python SDK v2](https://py.sdk.modelcontextprotocol.io/v2/)
- [FastAPI OAuth2 and JWT](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)
- [OpenTelemetry Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/)
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)

## License

MIT. See [LICENSE](LICENSE).
