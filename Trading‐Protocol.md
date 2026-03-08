# Trading Protocol - x402 Integration

## Overview

The Trading Protocol enables autonomous agent-to-agent commerce through the x402 protocol, providing decentralized wallet management and smart contract capabilities for each parcel agent.

## x402 Protocol Architecture

### Wallet Management

```python
from x402 import Wallet, Transaction

class X402Wallet:
    def __init__(self, parcel_id: str):
        self.parcel_id = parcel_id
        self.private_key = self._generate_key()
        self.wallet = Wallet(self.private_key)
        self.address = self.wallet.address
        
    def get_balance(self, token: str = "USDC") -> float:
        return self.wallet.get_balance(token)
    
    def send_transaction(self, to_address: str, amount: float, token: str):
        tx = Transaction(
            from_address=self.address,
            to_address=to_address,
            amount=amount,
            token=token
        )
        return self.wallet.sign_and_send(tx)
```

## Smart Contract Integration

### Contract Templates

#### 1. Resource Exchange Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract ResourceExchange {
    struct Trade {
        address parcelA;
        address parcelB;
        string resourceType;
        uint256 amount;
        uint256 price;
        bool completed;
    }
    
    mapping(bytes32 => Trade) public trades;
    
    function createTrade(
        address _parcelB,
        string memory _resourceType,
        uint256 _amount,
        uint256 _price
    ) public returns (bytes32) {
        bytes32 tradeId = keccak256(
            abi.encodePacked(msg.sender, _parcelB, block.timestamp)
        );
        
        trades[tradeId] = Trade({
            parcelA: msg.sender,
            parcelB: _parcelB,
            resourceType: _resourceType,
            amount: _amount,
            price: _price,
            completed: false
        });
        
        return tradeId;
    }
    
    function completeTrade(bytes32 _tradeId) public payable {
        Trade storage trade = trades[_tradeId];
        require(msg.sender == trade.parcelB, "Not authorized");
        require(msg.value >= trade.price, "Insufficient payment");
        require(!trade.completed, "Trade already completed");
        
        payable(trade.parcelA).transfer(trade.price);
        trade.completed = true;
    }
}
```

#### 2. Service Agreement Contract

```solidity
contract ServiceAgreement {
    struct Agreement {
        address provider;
        address client;
        string serviceType;
        uint256 duration;
        uint256 payment;
        uint256 startTime;
        bool active;
    }
    
    mapping(bytes32 => Agreement) public agreements;
    
    function createAgreement(
        address _client,
        string memory _serviceType,
        uint256 _duration,
        uint256 _payment
    ) public returns (bytes32) {
        bytes32 agreementId = keccak256(
            abi.encodePacked(msg.sender, _client, block.timestamp)
        );
        
        agreements[agreementId] = Agreement({
            provider: msg.sender,
            client: _client,
            serviceType: _serviceType,
            duration: _duration,
            payment: _payment,
            startTime: block.timestamp,
            active: true
        });
        
        return agreementId;
    }
}
```

## Stablecoin Integration

### USDC/USDT Support

```python
class StablecoinManager:
    USDC_ADDRESS = "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48"
    USDT_ADDRESS = "0xdAC17F958D2ee523a2206206994597C13D831ec7"
    
    def __init__(self, wallet: X402Wallet):
        self.wallet = wallet
        self.usdc = self._init_token_contract(self.USDC_ADDRESS)
        self.usdt = self._init_token_contract(self.USDT_ADDRESS)
    
    def transfer_usdc(self, to_address: str, amount: float):
        amount_wei = int(amount * 10**6)  # USDC has 6 decimals
        return self.usdc.transfer(to_address, amount_wei)
    
    def approve_spending(self, spender: str, amount: float, token: str = "USDC"):
        contract = self.usdc if token == "USDC" else self.usdt
        amount_wei = int(amount * 10**6)
        return contract.approve(spender, amount_wei)
```

## Trading Workflows

### Autonomous Trading Agent

```python
class TradingAgent:
    def __init__(self, parcel_agent: ParcelAgent):
        self.agent = parcel_agent
        self.wallet = parcel_agent.wallet
        self.market = MarketAnalyzer()
        
    async def execute_trade(self, resource: str, amount: float):
        # Analyze market conditions
        market_data = await self.market.get_price(resource)
        
        # Use AI to determine optimal trade
        decision = await self.agent.sentient.make_decision({
            "action": "trade",
            "resource": resource,
            "amount": amount,
            "market_price": market_data["price"],
            "my_inventory": self.agent.state.resources
        })
        
        if decision["should_trade"]:
            # Execute the trade
            trade = await self._create_trade_contract(
                resource=resource,
                amount=amount,
                price=decision["offer_price"]
            )
            return trade
        
        return None
    
    async def negotiate_price(self, counterparty: str, resource: str, base_price: float):
        # AI-powered negotiation
        negotiations = []
        current_offer = base_price
        
        for round in range(5):  # Max 5 negotiation rounds
            response = await self.agent.sentient.negotiate({
                "counterparty": counterparty,
                "resource": resource,
                "current_offer": current_offer,
                "history": negotiations
            })
            
            if response["accept"]:
                return current_offer
            
            current_offer = response["counter_offer"]
            negotiations.append(response)
        
        return None
```

## API Gateway Integration

### x402 REST API

```python
class X402Gateway:
    BASE_URL = "https://x402.org/api/v1"
    
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.session = requests.Session()
        self.session.headers.update({"Authorization": f"Bearer {api_key}"})
    
    def get_wallet_info(self, address: str):
        response = self.session.get(f"{self.BASE_URL}/wallet/{address}")
        return response.json()
    
    def get_transaction_history(self, address: str, limit: int = 100):
        response = self.session.get(
            f"{self.BASE_URL}/transactions/{address}",
            params={"limit": limit}
        )
        return response.json()
    
    def broadcast_transaction(self, signed_tx: str):
        response = self.session.post(
            f"{self.BASE_URL}/broadcast",
            json={"transaction": signed_tx}
        )
        return response.json()
```

## Security Best Practices

### 1. Private Key Management
- Never expose private keys in logs or responses
- Use hardware security modules (HSM) for production
- Implement key rotation policies
- Encrypt keys at rest

### 2. Transaction Validation
```python
def validate_transaction(tx: Transaction) -> bool:
    # Check balance
    if tx.amount > get_balance(tx.from_address):
        return False
    
    # Verify signature
    if not verify_signature(tx):
        return False
    
    # Check gas limits
    if tx.gas > MAX_GAS_LIMIT:
        return False
    
    # Validate recipient
    if not is_valid_address(tx.to_address):
        return False
    
    return True
```

### 3. Rate Limiting
- Limit transactions per agent per hour
- Implement cooldown periods for large trades
- Monitor for suspicious activity patterns

## Monitoring & Analytics

### Transaction Monitoring

```python
class TransactionMonitor:
    def __init__(self):
        self.metrics = MetricsCollector()
    
    def log_transaction(self, tx: Transaction):
        self.metrics.record({
            "type": "transaction",
            "from": tx.from_address,
            "to": tx.to_address,
            "amount": tx.amount,
            "token": tx.token,
            "status": tx.status,
            "timestamp": time.time()
        })
    
    def get_agent_trading_volume(self, parcel_id: str, period: str = "24h"):
        return self.metrics.query({
            "parcel_id": parcel_id,
            "timeframe": period
        })
```

## Testing

```bash
# Test wallet creation
pytest tests/trading/test_wallet.py

# Test smart contracts
npx hardhat test

# Test trading workflows
pytest tests/trading/test_trading_agent.py

# Integration tests
pytest tests/integration/test_x402_integration.py
```

## Deployment

### Smart Contract Deployment

```bash
# Deploy to testnet
npx hardhat run scripts/deploy_contracts.js --network goerli

# Verify contracts
npx hardhat verify --network goerli CONTRACT_ADDRESS

# Deploy to mainnet
npx hardhat run scripts/deploy_contracts.js --network mainnet
```

## See Also

- [[Agent-System]]
- [[MCP-Integration]]
- [[API-Reference]]