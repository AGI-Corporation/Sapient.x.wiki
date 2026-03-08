# Trading Protocol & x402 Wallet Integration

## 💰 Overview

The Trading Protocol layer enables autonomous agent-to-agent transactions using the x402 protocol. Each parcel agent is equipped with a sovereign wallet, enabling real-time trades, contract signing, and stablecoin payments without human intervention.

## 💼 Wallet Architecture

### x402 Wallet Setup

```python
from x402 import X402Client, Wallet
from decimal import Decimal

class ParcelWallet:
    def __init__(self, private_key: str):
        self.client = X402Client(
            gateway=os.getenv("X402_GATEWAY"),
            private_key=private_key
        )
        self.wallet = Wallet(private_key)
        self.address = self.wallet.address
        
    async def get_balance(self, token: str = "USDC") -> Decimal:
        return await self.client.get_balance(self.address, token)
        
    async def send(self, to: str, amount: Decimal, token: str = "USDC"):
        tx = await self.client.transfer(
            from_address=self.address,
            to_address=to,
            amount=amount,
            token=token
        )
        return await tx.wait()
        
    def sign(self, data: dict) -> str:
        return self.wallet.sign_message(json.dumps(data))
```

### Multi-Token Support

```python
SUPPORTED_TOKENS = {
    "USDC": {
        "contract": "0xA0b86a33E6441...",
        "decimals": 6,
        "network": "ethereum"
    },
    "USDT": {
        "contract": "0xdAC17F958D2...",
        "decimals": 6,
        "network": "ethereum"
    },
    "DAI": {
        "contract": "0x6B175474E890...",
        "decimals": 18,
        "network": "ethereum"
    }
}
```

## 🤝 Trade Execution

### Trade Flow

```
[Agent A] --> Request Trade --> [Agent B]
     |                              |
     |<-- Send Quote <-------------|  
     |                              |
     |--> Accept/Reject Quote ----->|
     |                              |
     |--> Lock Escrow --------------|
     |         |                    |
     |    [x402 Protocol]          |
     |         |                    |
     |<-- Release Funds -----------|
     |                              |
[Complete Trade]            [Complete Trade]
```

### Trade Implementation

```python
class TradeExecutor:
    def __init__(self, wallet: ParcelWallet):
        self.wallet = wallet
        self.x402 = X402Client(gateway=os.getenv("X402_GATEWAY"))
        
    async def initiate_trade(
        self,
        buyer: str,
        seller: str,
        resource: str,
        amount: float,
        price: Decimal
    ) -> TradeReceipt:
        # Create trade proposal
        trade = Trade(
            buyer=buyer,
            seller=seller,
            resource=resource,
            amount=amount,
            price=price,
            expiry=datetime.now() + timedelta(minutes=5)
        )
        
        # Lock funds in escrow
        escrow_tx = await self.x402.lock_escrow(
            from_addr=buyer,
            amount=price,
            trade_id=trade.id
        )
        
        # Notify seller
        await self.notify_seller(seller, trade)
        
        # Wait for confirmation
        confirmed = await self.wait_confirmation(trade.id)
        
        if confirmed:
            # Release funds
            release_tx = await self.x402.release_escrow(trade.id)
            return TradeReceipt(trade=trade, tx=release_tx)
        else:
            # Return funds
            await self.x402.refund_escrow(trade.id)
            raise TradeFailedException(trade.id)
```

## 📄 Smart Contracts

### Parcel Service Agreement

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract ParcelServiceAgreement {
    struct Agreement {
        address parcelA;
        address parcelB;
        string serviceType;
        uint256 amount;
        uint256 startTime;
        uint256 endTime;
        bool parcelASigned;
        bool parcelBSigned;
        bool active;
    }
    
    mapping(bytes32 => Agreement) public agreements;
    IERC20 public usdc;
    
    event AgreementCreated(bytes32 indexed agreementId);
    event AgreementSigned(bytes32 indexed agreementId, address signer);
    event AgreementExecuted(bytes32 indexed agreementId);
    
    constructor(address _usdc) {
        usdc = IERC20(_usdc);
    }
    
    function createAgreement(
        address _parcelB,
        string memory _serviceType,
        uint256 _amount,
        uint256 _duration
    ) external returns (bytes32) {
        bytes32 agreementId = keccak256(
            abi.encodePacked(
                msg.sender, _parcelB, block.timestamp
            )
        );
        
        agreements[agreementId] = Agreement({
            parcelA: msg.sender,
            parcelB: _parcelB,
            serviceType: _serviceType,
            amount: _amount,
            startTime: block.timestamp,
            endTime: block.timestamp + _duration,
            parcelASigned: true,
            parcelBSigned: false,
            active: false
        });
        
        emit AgreementCreated(agreementId);
        return agreementId;
    }
    
    function signAgreement(bytes32 _agreementId) external {
        Agreement storage agreement = agreements[_agreementId];
        require(msg.sender == agreement.parcelB, "Not authorized");
        
        agreement.parcelBSigned = true;
        agreement.active = true;
        
        // Transfer funds to contract
        usdc.transferFrom(
            agreement.parcelA, 
            address(this), 
            agreement.amount
        );
        
        emit AgreementSigned(_agreementId, msg.sender);
    }
    
    function executeAgreement(bytes32 _agreementId) external {
        Agreement storage agreement = agreements[_agreementId];
        require(agreement.active, "Agreement not active");
        require(block.timestamp >= agreement.endTime, "Not yet complete");
        
        usdc.transfer(agreement.parcelB, agreement.amount);
        agreement.active = false;
        
        emit AgreementExecuted(_agreementId);
    }
}
```

## 📊 Stablecoin Integration

### USDC Payment Flow

```python
class StablecoinManager:
    def __init__(self):
        self.w3 = Web3(Web3.HTTPProvider(os.getenv("ETH_RPC_URL")))
        self.usdc = self.w3.eth.contract(
            address=os.getenv("USDC_CONTRACT_ADDRESS"),
            abi=USDC_ABI
        )
        
    async def approve_spending(
        self, 
        spender: str, 
        amount: int,
        from_wallet: ParcelWallet
    ):
        """Approve contract to spend USDC on behalf of agent"""
        tx = self.usdc.functions.approve(
            spender, amount
        ).build_transaction({
            'from': from_wallet.address,
            'nonce': self.w3.eth.get_transaction_count(from_wallet.address),
            'gas': 100000,
            'gasPrice': self.w3.eth.gas_price
        })
        
        signed = from_wallet.wallet.sign_transaction(tx)
        return self.w3.eth.send_raw_transaction(signed.rawTransaction)
        
    async def get_price_in_usdc(self, resource: str, amount: float) -> Decimal:
        """Get current USDC price for resource"""
        # Integrate with price oracle
        price = await self.oracle.get_price(resource)
        return Decimal(str(price * amount))
```

## 📡 Market Data

### Agent Market Integration

```python
class ParcelMarket:
    def __init__(self):
        self.price_feeds = {}
        self.order_book = {}
        
    async def get_market_price(self, resource: str) -> float:
        """Get current market price for a resource type"""
        if resource in self.price_feeds:
            return self.price_feeds[resource]
        raise ResourceNotFoundError(resource)
        
    async def post_offer(
        self,
        agent_id: str,
        resource: str,
        amount: float,
        price_per_unit: Decimal,
        expiry_seconds: int = 300
    ):
        offer = MarketOffer(
            agent_id=agent_id,
            resource=resource,
            amount=amount,
            price_per_unit=price_per_unit,
            created_at=datetime.now(),
            expires_at=datetime.now() + timedelta(seconds=expiry_seconds)
        )
        self.order_book[offer.id] = offer
        await self.broadcast_offer(offer)
        return offer.id
        
    async def match_offers(self):
        """Automatically match buyers and sellers"""
        while True:
            for resource in self.order_book:
                buyers = self.get_buy_orders(resource)
                sellers = self.get_sell_orders(resource)
                await self.execute_matches(buyers, sellers)
            await asyncio.sleep(1)
```

## 🔐 Security

### Transaction Signing

```python
import hashlib
from eth_account.messages import encode_defunct

class TransactionSigner:
    def sign_trade(self, trade: Trade, wallet: ParcelWallet) -> str:
        trade_hash = hashlib.sha256(
            json.dumps(trade.to_dict(), sort_keys=True).encode()
        ).hexdigest()
        
        message = encode_defunct(text=trade_hash)
        signed = wallet.wallet.sign_message(message)
        return signed.signature.hex()
        
    def verify_signature(self, trade: Trade, signature: str, address: str) -> bool:
        trade_hash = hashlib.sha256(
            json.dumps(trade.to_dict(), sort_keys=True).encode()
        ).hexdigest()
        
        message = encode_defunct(text=trade_hash)
        recovered = Account.recover_message(message, signature=signature)
        return recovered.lower() == address.lower()
```

## 🧪 Testing Trades

```bash
# Run trading tests
pytest tests/test_trading.py -v

# Test with testnet
export X402_NETWORK=goerli
pytest tests/integration/test_trades.py

# Load test
locust -f tests/load/trade_load_test.py
```

## 📚 Next Steps

- [[MCP Integration]] - Route.X plugin system
- [[API Reference]] - Complete API docs
- [[Agent System]] - Back to agent architecture