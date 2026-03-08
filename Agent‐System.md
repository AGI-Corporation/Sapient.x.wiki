# Agent System Architecture

## 🤖 Overview

The Agent System is the core intelligence layer of Web4AGI, providing autonomous decision-making capabilities for each parcel in the virtual environment. Built on Sentient Foundation models and orchestrated through LangGraph, each agent operates independently while maintaining seamless communication with the broader network.

## 🏛️ Architecture

### Agent Lifecycle

```python
class ParcelAgent:
    def __init__(self, parcel_id, wallet_address):
        self.parcel_id = parcel_id
        self.wallet = X402Wallet(wallet_address)
        self.brain = SentientFoundation(model="sentient-70b")
        self.memory = AgentMemory()
        self.state = AgentState()
        
    async def perceive(self):
        """Gather data from environment and MCP sources"""
        
    async def reason(self):
        """Use Sentient Foundation for decision-making"""
        
    async def act(self):
        """Execute actions via x402 protocol and API calls"""
        
    async def communicate(self):
        """Send/receive messages via Route.X MCP"""
```

### State Management

```python
@dataclass
class AgentState:
    position: Tuple[float, float, float]  # 3D coordinates
    resources: Dict[str, float]  # Available resources
    wallet_balance: Decimal  # USDC balance
    contracts: List[SmartContract]  # Active contracts
    neighbors: List[str]  # Adjacent parcel agents
    goals: List[Goal]  # Current objectives
    reputation: float  # Trust score (0-1)
```

## 🧠 Sentient Foundation Integration

### Model Configuration

```python
from langchain_community.chat_models import ChatOpenAI
from sentient import SentientClient

client = SentientClient(
    api_key=os.getenv("SENTIENT_API_KEY"),
    base_url="https://api.sentientfoundation.ai/v1"
)

llm = ChatOpenAI(
    model="sentient-70b",
    temperature=0.7,
    openai_api_key=client.api_key,
    openai_api_base=client.base_url
)
```

### Reasoning Pipeline

```python
from langgraph.graph import StateGraph, END

def create_agent_graph():
    workflow = StateGraph(AgentState)
    
    # Define reasoning nodes
    workflow.add_node("perceive", perceive_node)
    workflow.add_node("analyze", analyze_node)
    workflow.add_node("plan", plan_node)
    workflow.add_node("execute", execute_node)
    workflow.add_node("reflect", reflect_node)
    
    # Define edges
    workflow.add_edge("perceive", "analyze")
    workflow.add_edge("analyze", "plan")
    workflow.add_edge("plan", "execute")
    workflow.add_edge("execute", "reflect")
    workflow.add_conditional_edges(
        "reflect",
        should_continue,
        {"continue": "perceive", "end": END}
    )
    
    workflow.set_entry_point("perceive")
    return workflow.compile()
```

## 💬 MCP Communication

### Message Protocol

```python
from mcp import MCPClient, Message

class AgentCommunication:
    def __init__(self, agent_id: str):
        self.mcp = MCPClient(
            server_url=os.getenv("MCP_SERVER_URL"),
            agent_id=agent_id
        )
        
    async def send_message(self, recipient: str, content: dict):
        message = Message(
            sender=self.agent_id,
            recipient=recipient,
            type="parcel-communication",
            payload=content,
            signature=self.wallet.sign(content)
        )
        await self.mcp.send(message)
        
    async def broadcast(self, content: dict, radius: float = 100.0):
        """Broadcast to nearby agents within radius"""
        neighbors = await self.get_neighbors(radius)
        for neighbor in neighbors:
            await self.send_message(neighbor, content)
```

## 🧑 Agent Capabilities

### 1. Resource Management

```python
class ResourceManager:
    async def optimize_resources(self, agent: ParcelAgent):
        """Use AI to optimize resource allocation"""
        prompt = f"""
        Current resources: {agent.state.resources}
        Goals: {agent.state.goals}
        Neighbors: {agent.state.neighbors}
        
        Determine optimal resource allocation strategy.
        """
        
        response = await agent.brain.agenerate(prompt)
        return self.parse_allocation(response)
        
    async def trade_resources(self, agent: ParcelAgent, resource: str, amount: float):
        """Initiate resource trade with neighbors"""
        offers = await self.request_quotes(agent, resource, amount)
        best_offer = self.select_best(offers)
        return await self.execute_trade(agent, best_offer)
```

### 2. Autonomous Trading

```python
class TradingAgent:
    async def evaluate_trade(self, offer: TradeOffer) -> bool:
        """Use AI to evaluate trade offers"""
        context = {
            "offer": offer.to_dict(),
            "current_state": self.agent.state.to_dict(),
            "market_data": await self.get_market_data(),
            "reputation": await self.get_reputation(offer.sender)
        }
        
        prompt = f"""
        Analyze this trade offer:
        {json.dumps(context, indent=2)}
        
        Should we accept? Provide reasoning.
        """
        
        decision = await self.agent.brain.agenerate(prompt)
        return self.parse_decision(decision)
```

### 3. Smart Contract Execution

```python
from web3 import Web3
from eth_account import Account

class ContractManager:
    async def create_contract(self, terms: dict) -> str:
        """Create and deploy smart contract"""
        contract_code = await self.generate_contract(terms)
        compiled = self.compile_solidity(contract_code)
        
        tx = await self.deploy_contract(
            compiled,
            self.agent.wallet.get_signer()
        )
        
        return tx.contract_address
        
    async def sign_contract(self, contract_address: str, agent: ParcelAgent):
        """Sign existing contract"""
        contract = self.w3.eth.contract(
            address=contract_address,
            abi=self.get_abi()
        )
        
        tx = contract.functions.sign().build_transaction({
            'from': agent.wallet.address,
            'nonce': await self.w3.eth.get_transaction_count(agent.wallet.address),
            'gas': 200000,
        })
        
        signed = agent.wallet.sign_transaction(tx)
        return await self.w3.eth.send_raw_transaction(signed.rawTransaction)
```

## 📊 Performance Optimization

### Batching and Caching

```python
class AgentOptimizer:
    def __init__(self):
        self.cache = Redis(host='localhost', port=6379)
        self.batch_size = 10
        self.batch_queue = []
        
    async def batch_inference(self, prompts: List[str]):
        """Batch multiple AI requests for efficiency"""
        if len(prompts) < self.batch_size:
            self.batch_queue.extend(prompts)
            return
            
        responses = await self.llm.abatch(prompts)
        return responses
        
    async def cached_query(self, key: str, query_fn):
        """Cache expensive queries"""
        cached = await self.cache.get(key)
        if cached:
            return json.loads(cached)
            
        result = await query_fn()
        await self.cache.setex(key, 300, json.dumps(result))
        return result
```

## 🔍 Monitoring and Debugging

### Agent Metrics

```python
from prometheus_client import Counter, Histogram, Gauge

class AgentMetrics:
    decisions_made = Counter('agent_decisions_total', 'Total decisions')
    decision_time = Histogram('agent_decision_seconds', 'Decision time')
    wallet_balance = Gauge('agent_wallet_balance', 'Wallet balance')
    active_contracts = Gauge('agent_contracts_active', 'Active contracts')
    
    @staticmethod
    def record_decision(agent_id: str, duration: float):
        AgentMetrics.decisions_made.inc()
        AgentMetrics.decision_time.observe(duration)
```

### Logging

```python
import logging
from pythonjsonlogger import jsonlogger

logger = logging.getLogger('web4agi.agent')
handler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter()
handler.setFormatter(formatter)
logger.addHandler(handler)

logger.info('Agent decision', extra={
    'agent_id': agent.parcel_id,
    'action': 'trade',
    'amount': 100,
    'resource': 'energy'
})
```

## 🧪 Testing

### Unit Tests

```python
import pytest
from unittest.mock import Mock, AsyncMock

@pytest.mark.asyncio
async def test_agent_reasoning():
    agent = ParcelAgent("test-001", "0x123...")
    agent.brain = Mock()
    agent.brain.agenerate = AsyncMock(return_value="accept trade")
    
    decision = await agent.evaluate_trade(mock_offer)
    assert decision == True
    
@pytest.mark.asyncio
async def test_mcp_communication():
    agent = ParcelAgent("test-002", "0x456...")
    comm = AgentCommunication(agent.parcel_id)
    
    await comm.send_message("test-003", {"type": "hello"})
    # Assert message was sent
```

## 📚 Next Steps

- [[Trading Protocol]] - Learn about x402 wallet integration
- [[MCP Integration]] - Deep dive into Model Context Protocol
- [[API Reference]] - Complete API documentation

## 🔗 Related Resources

- [Sentient Foundation Docs](https://docs.sentientfoundation.ai)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [Agent Design Patterns](https://www.patterns.dev/agent-patterns)