# MCP Parcel Architecture

The Model Context Protocol (MCP) integration within Sapient OS enables each spatial parcel to operate as a context-aware autonomous agent. This architecture facilitates seamless data exchange, tool utilization, and cross-agent collaboration.

## Architectural Components

1. **Parcel Agent Host**: Each parcel is assigned a unique agent host that manages its local state and MCP server connection.
2. **Route.X Gateway**: Acts as the central hub for routing MCP messages between parcel agents and external services.
3. **Context Memory**: A persistent storage layer for each parcel, storing historical interactions, resource levels, and agent preferences.

## MCP Server Implementation

Each parcel agent runs a lightweight MCP server that exposes specific capabilities:

- `get_parcel_state`: Returns the current resource levels, ownership, and activity logs.
- `update_agent_logic`: Allows for dynamic updates to the agent's decision-making framework.
- `execute_trade`: Orchestrates resource trading with neighboring parcels.

## Data Flow Diagram

```mermaid
graph LR
    A[Parcel Agent] --> B[MCP Client]
    B --> C[Route.X Gateway]
    C --> D[External MCP Servers]
    C --> E[Neighboring Parcel Agents]
```

## Context-Aware Decision Making

The integration allows agents to pull context from multiple sources:
- **Spatial Context**: Proximity to other parcels and shared resources.
- **Economic Context**: Current market rates for resources (via x402 protocol).
- **Environmental Context**: Global system state and policy updates from AGI Corp.

## Local Development & Testing

Developers can simulate MCP parcel interactions locally using the `localhost:8001` testbed provided in the [Route.X repository](https://github.com/AGI-Corporation/Route.X).

```bash
# Start a local MCP parcel agent
python mcp_parcel_agent.py --id parcel_001 --port 8001
```