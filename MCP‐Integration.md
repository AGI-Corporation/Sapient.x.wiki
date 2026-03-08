# MCP Integration - Route.X Plugin System

## 🔌 Overview

The Model Context Protocol (MCP) integration connects all parcel agents through Route.X's universal plugin architecture. MCP enables standardized communication, context sharing, and tool access across the entire Web4AGI ecosystem, ensuring every agent can access shared resources and capabilities seamlessly.

## 🌐 Route.X Architecture

### MCP Server Configuration

```python
from mcp.server import MCPServer
from mcp.types import Resource, Tool, Prompt

class Web4AGIMCPServer:
    def __init__(self):
        self.server = MCPServer(
            name="web4agi-mcp",
            version="1.0.0"
        )
        self._register_tools()
        self._register_resources()
        
    def _register_tools(self):
        """Register available tools for all agents"""
        self.server.register_tool(
            name="get_parcel_data",
            description="Get data for a specific parcel",
            input_schema={
                "type": "object",
                "properties": {
                    "parcel_id": {"type": "string"},
                    "fields": {"type": "array", "items": {"type": "string"}}
                },
                "required": ["parcel_id"]
            },
            handler=self.handle_get_parcel
        )
        
        self.server.register_tool(
            name="initiate_trade",
            description="Initiate a trade between two parcels",
            input_schema={
                "type": "object",
                "properties": {
                    "buyer_parcel": {"type": "string"},
                    "seller_parcel": {"type": "string"},
                    "resource": {"type": "string"},
                    "amount": {"type": "number"}
                },
                "required": ["buyer_parcel", "seller_parcel", "resource", "amount"]
            },
            handler=self.handle_initiate_trade
        )
        
    def _register_resources(self):
        """Register shared resources for context"""
        self.server.register_resource(
            uri="web4agi://parcels",
            name="All Parcels",
            description="Complete list of registered parcels",
            handler=self.get_all_parcels
        )
        
        self.server.register_resource(
            uri="web4agi://market",
            name="Market Data",
            description="Current market prices and orders",
            handler=self.get_market_data
        )
```

## 🔍 MCP Client Integration

### Agent MCP Client

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

class AgentMCPClient:
    def __init__(self, agent_id: str):
        self.agent_id = agent_id
        self.session = None
        
    async def connect(self):
        """Connect to Route.X MCP server"""
        server_params = StdioServerParameters(
            command="python",
            args=["-m", "web4agi.mcp_server"],
            env={
                "ROUTE_X_BASE": os.getenv("ROUTE_X_BASE"),
                "AGENT_ID": self.agent_id
            }
        )
        
        async with stdio_client(server_params) as (read, write):
            async with ClientSession(read, write) as session:
                self.session = session
                await session.initialize()
                return self
                
    async def list_tools(self):
        """Get available tools from MCP server"""
        result = await self.session.list_tools()
        return [tool.name for tool in result.tools]
        
    async def call_tool(self, tool_name: str, args: dict):
        """Call a specific tool"""
        result = await self.session.call_tool(tool_name, args)
        return result.content
        
    async def read_resource(self, uri: str):
        """Read a shared resource"""
        result = await self.session.read_resource(uri)
        return result.contents
```

## 🚀 Route.X Plugin System

### Plugin Registration

```python
from routex import RouteXPlugin, register_plugin

@register_plugin(name="web4agi-parcel")
class ParcelPlugin(RouteXPlugin):
    version = "1.0.0"
    description = "Web4AGI Parcel Agent Plugin"
    
    def __init__(self):
        super().__init__()
        self.agents = {}
        
    async def on_connect(self, parcel_id: str, config: dict):
        """Called when a parcel connects to Route.X"""
        agent = ParcelAgent(
            parcel_id=parcel_id,
            wallet_address=config["wallet_address"]
        )
        self.agents[parcel_id] = agent
        await agent.start()
        return {"status": "connected", "agent_id": parcel_id}
        
    async def on_message(self, parcel_id: str, message: dict):
        """Handle incoming messages for a parcel"""
        agent = self.agents.get(parcel_id)
        if not agent:
            raise AgentNotFoundError(parcel_id)
        return await agent.process_message(message)
        
    async def on_disconnect(self, parcel_id: str):
        """Clean up when parcel disconnects"""
        agent = self.agents.pop(parcel_id, None)
        if agent:
            await agent.stop()
```

### Route.X Configuration

```yaml
# routex.config.yaml
server:
  host: 0.0.0.0
  port: 8001
  ssl: true

plugins:
  - name: web4agi-parcel
    module: src.plugins.parcel_plugin
    config:
      max_agents: 10000
      message_timeout: 30
      retry_count: 3

mcp:
  protocol_version: "2024-11-05"
  capabilities:
    tools: true
    resources: true
    prompts: true
    sampling: false

auth:
  type: x402
  gateway: https://x402.org/api/v1
  require_signature: true
```

## 📡 Message Bus

### Real-time Agent Communication

```python
import asyncio
from typing import AsyncGenerator

class MCPMessageBus:
    def __init__(self):
        self.subscribers: Dict[str, List[asyncio.Queue]] = {}
        self.message_history: List[MCPMessage] = []
        
    async def publish(
        self,
        channel: str,
        message: dict,
        sender: str
    ):
        """Publish message to a channel"""
        msg = MCPMessage(
            channel=channel,
            payload=message,
            sender=sender,
            timestamp=datetime.now()
        )
        self.message_history.append(msg)
        
        if channel in self.subscribers:
            for queue in self.subscribers[channel]:
                await queue.put(msg)
                
    async def subscribe(
        self,
        channel: str
    ) -> AsyncGenerator[MCPMessage, None]:
        """Subscribe to a channel"""
        queue = asyncio.Queue()
        
        if channel not in self.subscribers:
            self.subscribers[channel] = []
        self.subscribers[channel].append(queue)
        
        try:
            while True:
                msg = await queue.get()
                yield msg
        finally:
            self.subscribers[channel].remove(queue)
```

## 🤖 Agent Context Protocol

### Shared Context Management

```python
class SharedContext:
    """Shared context accessible by all parcel agents via MCP"""
    
    def __init__(self):
        self.world_state = {}
        self.agent_registry = {}
        self.market_data = {}
        self.contracts = {}
        
    async def update_parcel_state(self, parcel_id: str, state: dict):
        """Update global parcel state"""
        self.world_state[parcel_id] = {
            **state,
            "last_updated": datetime.now().isoformat()
        }
        
        # Notify neighboring agents
        neighbors = await self.get_neighbors(parcel_id)
        for neighbor in neighbors:
            await self.notify_state_change(neighbor, parcel_id, state)
            
    async def get_neighborhood_context(self, parcel_id: str, radius: float):
        """Get context for all parcels within radius"""
        all_parcels = list(self.world_state.items())
        nearby = []
        
        for pid, state in all_parcels:
            if pid != parcel_id:
                distance = self.calculate_distance(parcel_id, pid)
                if distance <= radius:
                    nearby.append({"parcel_id": pid, "state": state, "distance": distance})
                    
        return sorted(nearby, key=lambda x: x["distance"])
```

## 🔧 Tool Registry

### Available MCP Tools

| Tool Name | Description | Parameters |
|-----------|-------------|------------|
| `get_parcel_data` | Fetch parcel information | `parcel_id`, `fields` |
| `initiate_trade` | Start a trade between agents | `buyer`, `seller`, `resource`, `amount` |
| `sign_contract` | Sign a smart contract | `contract_address`, `terms` |
| `get_market_price` | Get current resource price | `resource` |
| `broadcast_message` | Send message to all nearby agents | `content`, `radius` |
| `get_wallet_balance` | Check agent wallet balance | `agent_id`, `token` |
| `optimize_route` | Get optimal routing path | `from_parcel`, `to_parcel` |
| `get_world_state` | Get full world state snapshot | `fields` |

## 🧪 Integration Testing

```python
import pytest
from mcp.test_client import create_test_client

@pytest.mark.asyncio
async def test_mcp_tool_call():
    client = await create_test_client("web4agi-mcp")
    
    # Test get_parcel_data tool
    result = await client.call_tool(
        "get_parcel_data",
        {"parcel_id": "parcel-001"}
    )
    
    assert result["parcel_id"] == "parcel-001"
    assert "wallet_balance" in result
    
@pytest.mark.asyncio
async def test_mcp_resource_read():
    client = await create_test_client("web4agi-mcp")
    
    # Test reading market data resource
    data = await client.read_resource("web4agi://market")
    assert "prices" in data
    assert len(data["prices"]) > 0
```

## 📚 Further Reading

- [[Agent System]] - Agent architecture
- [[Trading Protocol]] - x402 wallet integration  
- [[API Reference]] - Full API documentation
- [MCP Official Documentation](https://modelcontextprotocol.io)
- [Route.X GitHub](https://github.com/AGI-Corporation/Route.X)