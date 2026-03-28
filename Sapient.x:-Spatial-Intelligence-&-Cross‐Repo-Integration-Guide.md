# Sapient.x: Spatial Intelligence & Cross-Repo Integration Guide

> Last updated: March 2026 | Maintained by AGI Corporation

This guide documents how `Sapient.x` functions as the **spatial reasoning and knowledge graph backbone** for the AGI Corporation ecosystem, integrating with every active repo to provide context-aware intelligence, ontology management, and x402 micropayment-gated intelligence services.

---

## What Is Sapient.x?

**Sapient.x** is AGI Corporation's spatial intelligence platform. It combines:

- **Neo4j-backed knowledge graph** — multi-dimensional ontology of agents, capabilities, and relationships
- **Spatial.io metaverse layer** — embodied agent presence in virtual environments
- **x402 payment rail** — micropayment-gated API access for monetized intelligence services
- **Sentient Foundation bridge** — decentralized AI coordination protocol
- **Cross-repo reasoning API** — context enrichment for all AGI Corp agents

---

## Architecture Overview

```
Sapient.x
├── knowledge_graph/       # Neo4j ontology engine
│   ├── schema/            # Node/edge type definitions
│   ├── ingestion/         # Cross-repo data ingestion pipelines
│   └── query_api/         # GraphQL + REST query interface
├── spatial_layer/         # Spatial.io metaverse integration
│   ├── world_state/       # Virtual environment agent tracking
│   └── presence_api/      # Agent embodiment management
├── x402_gateway/          # Micropayment-gated intelligence API
├── sentient_bridge/       # Sentient Foundation protocol adapter
├── reasoning_engine/      # LLM-augmented graph reasoning
└── api/                   # Unified REST + WebSocket API
```

---

## Knowledge Graph Schema

### Core Node Types

| Node Type | Description | Key Properties |
|---|---|---|
| `Agent` | Any AGI Corp agent | id, capabilities[], epoch, status |
| `EpochEvent` | Evolution-agent epoch record | version, fitness_score, mutations[] |
| `ComplianceRecord` | CMMC audit entry | domain, control_id, status, timestamp |
| `Route` | Route.X delivery path | origin, destination, modality, cost |
| `CodeArtifact` | CactusRalph-generated code | language, template, quality_score |
| `SafetyPolicy` | guardrails- policy rule | policy_id, severity, action |
| `ParcelAgent` | Delivery agent entity | agent_id, location, load, route_id |

### Core Relationship Types

```cypher
// Agent capability relationships
(Agent)-[:HAS_CAPABILITY]->(Capability)
(Agent)-[:EVOLVED_FROM]->(EpochEvent)
(Agent)-[:GOVERNED_BY]->(SafetyPolicy)

// Cross-system relationships
(Route)-[:MONITORED_BY]->(ComplianceRecord)
(CodeArtifact)-[:GENERATED_BY]->(Agent)
(ParcelAgent)-[:ASSIGNED_TO]->(Route)
```

---

## Cross-Repo Integration Map

### evolution-agent
- Each epoch commit creates an `EpochEvent` node in the Sapient.x graph
- New capabilities discovered post-epoch are added as `Capability` nodes
- Sapient.x reasoning engine uses epoch history to predict future mutation paths
- Integration: `POST /sapient/ingest/epoch` ← evolution-agent webhook

### guardrails-
- Safety policy violations are logged as `SafetyEvent` nodes
- Sapient.x provides **contextual risk scoring** for guardrails- policy decisions
- Real-time policy query: `GET /sapient/context/agent/{agent_id}/risk-score`
- Guardrails subscribes to Sapient.x ontology updates for policy auto-refresh

### CMMC-Compliance-Agent
- All compliance assessments stored as `ComplianceRecord` nodes
- Sapient.x generates **compliance graph traversals** for audit reporting
- CMMC agent queries Sapient.x to identify cross-domain compliance gaps
- Integration: `GET /sapient/graph/compliance/gaps?domain=all`

### Route.X
- Delivery routes and parcel agents tracked as spatial entities
- Sapient.x provides **route optimization context** via graph analysis
- Real-time demand signals ingested: `POST /sapient/ingest/route-event`
- Route.X planner queries spatial graph for historical routing patterns

### CactusRalph-Coder
- Generated code artifacts cataloged in Sapient.x knowledge graph
- Sapient.x provides **code pattern recommendations** based on graph similarity
- Template registry stored as graph nodes with relationship to use cases

---

## x402 Micropayment API Gateway

Sapient.x intelligence services are available via the **x402 payment protocol**:

```yaml
x402_services:
  - endpoint: /sapient/query/graph
    price_per_call: 0.001 USDC
    description: Graph traversal query
  - endpoint: /sapient/reasoning/context
    price_per_call: 0.005 USDC
    description: LLM-augmented contextual reasoning
  - endpoint: /sapient/spatial/agent-locate
    price_per_call: 0.002 USDC
    description: Real-time agent spatial location
  - endpoint: /sapient/compliance/report
    price_per_call: 0.01 USDC
    description: Full compliance graph report
```

---

## Sentient Foundation Integration

```python
from sapient_x.sentient_bridge import SentientAdapter

adapter = SentientAdapter(
    network="mainnet",
    agent_id="sapient-x-agi-corp"
)

# Register as intelligence provider on Sentient network
adapter.register_provider(
    capabilities=["knowledge_graph", "spatial_reasoning", "compliance_analysis"],
    pricing_model="x402"
)

# Receive intelligence requests from Sentient network
@adapter.on_request("knowledge_query")
def handle_knowledge_request(query: dict):
    return graph.query(query["cypher"])
```

---

## Spatial.io Metaverse Layer

Agents from across the AGI Corp ecosystem can be **embodied** in Sapient.x's Spatial.io world:

| Agent | Spatial Representation | Interaction Mode |
|---|---|---|
| evolution-agent | Morphing avatar (changes per epoch) | Broadcast announcements |
| Route.X planner | Map overlay entity | Route visualization |
| CMMC agent | Audit room presence | Compliance dashboard |
| CactusRalph-Coder | Code workspace avatar | Live code generation |
| guardrails- | Security perimeter entity | Policy enforcement alerts |

---

## API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/sapient/query/graph` | POST | Execute Cypher or GraphQL query |
| `/sapient/ingest/{source}` | POST | Ingest data from a repo/agent |
| `/sapient/reasoning/context` | POST | Get contextual reasoning for agent |
| `/sapient/spatial/world-state` | GET | Current spatial world state |
| `/sapient/compliance/report` | GET | Generate compliance graph report |
| `/sapient/ontology/schema` | GET | Full ontology schema definition |

---

## Related Wiki Pages

- [Guardrails: AGI Corp Cross-Repo Integration Guide](https://github.com/AGI-Corporation/guardrails-/wiki/Guardrails:-AGI-Corp-Cross%E2%80%90Repo-Integration-Guide)
- [Evolution-Agent: Epoch Lifecycle Guide](https://github.com/AGI-Corporation/evolution-agent/wiki/Evolution%E2%80%90Agent:-Epoch-Lifecycle-&-Cross%E2%80%90Repo-Integration-Guide)
- [Discussions: Spatial Graph Architecture](https://github.com/AGI-Corporation/Sapient.x/discussions)
