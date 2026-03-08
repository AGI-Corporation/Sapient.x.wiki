# Stablecoin & Universal Exchange System

## 💱 Overview

The Stablecoin & Universal Exchange system provides the economic foundation for Web4AGI, enabling parcel agents to conduct seamless value exchange using USD-pegged stable digital currencies. This system integrates with the Universal Exchange Apparatus to provide liquidity, pricing, and cross-asset trading capabilities.

## 🪙 Supported Stablecoins

### Primary Trading Pair: USDC

**USDC (USD Coin)** is the primary stablecoin for Web4AGI transactions.

- **Issuer**: Circle
- **Peg**: 1 USDC = 1 USD
- **Network**: Ethereum Mainnet, Polygon, Arbitrum
- **Contract**: `0xA0b86a33E6441...` (Ethereum)
- **Decimals**: 6

### Secondary Stablecoins

| Token | Issuer | Network | Use Case |
|-------|--------|---------|----------|
| USDT | Tether | Ethereum | High liquidity trading |
| DAI | MakerDAO | Ethereum | Decentralized collateral |
| BUSD | Binance/Paxos | BSC | Cross-chain settlements |

## 🏛️ Universal Exchange Architecture

### Exchange Apparatus Components

```
┌─────────────────────────────────────────────┐
│      Universal Exchange Apparatus           │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────┐  ┌──────────────┐        │
│  │ Price Oracle│──│ Liquidity    │        │
│  │  (Chainlink)│  │ Pool Manager │        │
│  └─────────────┘  └──────────────┘        │
│                                             │
│  ┌─────────────┐  ┌──────────────┐        │
│  │   Order     │──│  Settlement  │        │
│  │   Book      │  │    Engine    │        │
│  └─────────────┘  └──────────────┘        │
│                                             │
│  ┌─────────────────────────────────┐      │
│  │  Automated Market Maker (AMM)   │      │
│  │  (Uniswap V3 Integration)       │      │
│  └─────────────────────────────────┘      │
└─────────────────────────────────────────────┘
           ▲
           │
    ┌──────┴──────┐
    │   Parcel    │
    │   Agents    │
    └─────────────┘
```

## 💸 Price Oracle Integration

### Chainlink Data Feeds

All pricing data is sourced from Chainlink oracles for maximum reliability.

```python
from web3 import Web3

class PriceOracle:
    """Chainlink price oracle for stablecoin rates"""
    
    CHAINLINK_USD_FEEDS = {
        "ETH/USD": "0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419",
        "BTC/USD": "0xF4030086522a5bEEa4988F8cA5B36dbC97BeE88c",
        "USDC/USD": "0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6"
    }
    
    def __init__(self, w3: Web3):
        self.w3 = w3
        self.feeds = {}
        self._init_feeds()
        
    def get_price(self, pair: str) -> float:
        """Get latest price from Chainlink feed"""
        feed = self.feeds[pair]
        latest_data = feed.functions.latestRoundData().call()
        price = latest_data[1] / 10**8  # Chainlink uses 8 decimals
        return price
        
    def get_resource_price_usdc(self, resource: str) -> float:
        """Convert resource to USDC price"""
        # Example: 1 energy unit = 0.50 USDC
        base_prices = {
            "energy": 0.50,
            "data": 0.10,
            "compute": 2.00,
            "bandwidth": 0.05
        }
        return base_prices.get(resource, 0)
```

## 🔄 Automated Market Maker (AMM)

### Uniswap V3 Integration

Parcels can provide liquidity and trade via Uniswap V3 pools.

```python
from uniswap import Uniswap

class ParcelAMM:
    """Interface to Uniswap V3 for parcel trading"""
    
    def __init__(self, wallet: ParcelWallet):
        self.wallet = wallet
        self.uniswap = Uniswap(
            address=wallet.address,
            private_key=wallet.private_key,
            version=3
        )
        
    async def provide_liquidity(
        self,
        token_a: str,
        token_b: str,
        amount_a: int,
        amount_b: int,
        fee_tier: int = 3000  # 0.3%
    ):
        """Add liquidity to Uniswap pool"""
        pool = self.uniswap.get_pool(token_a, token_b, fee_tier)
        tx = await pool.mint(
            recipient=self.wallet.address,
            tickLower=-887220,
            tickUpper=887220,
            amount0Desired=amount_a,
            amount1Desired=amount_b
        )
        return tx
        
    async def swap_exact_input(
        self,
        token_in: str,
        token_out: str,
        amount_in: int,
        slippage: float = 0.01
    ):
        """Swap tokens with exact input amount"""
        min_out = await self.calculate_min_output(token_in, token_out, amount_in, slippage)
        
        tx = self.uniswap.make_trade(
            input_token=token_in,
            output_token=token_out,
            qty=amount_in,
            recipient=self.wallet.address
        )
        return tx
```

## 📊 Market Making Strategies

### Grid Trading Bot

```python
class GridTradingBot:
    """Automated grid trading for parcel agents"""
    
    def __init__(
        self,
        agent: ParcelAgent,
        base_asset: str = "USDC",
        quote_asset: str = "ENERGY_TOKEN",
        grid_levels: int = 10,
        price_range: tuple = (0.45, 0.55)
    ):
        self.agent = agent
        self.base_asset = base_asset
        self.quote_asset = quote_asset
        self.grid_levels = grid_levels
        self.price_range = price_range
        self.active_orders = []
        
    async def initialize_grid(self):
        """Place buy/sell orders across price grid"""
        low, high = self.price_range
        step = (high - low) / self.grid_levels
        
        for i in range(self.grid_levels):
            price = low + (i * step)
            
            # Place buy order below current price
            buy_order = await self.place_limit_buy(price, 10.0)
            self.active_orders.append(buy_order)
            
            # Place sell order above current price  
            sell_order = await self.place_limit_sell(price + step, 10.0)
            self.active_orders.append(sell_order)
            
    async def rebalance(self):
        """Check filled orders and rebalance grid"""
        for order in self.active_orders:
            if order.is_filled():
                await self.replace_order(order)
```

## 🔐 Security & Compliance

### Transaction Limits

```python
TRANSACTION_LIMITS = {
    "max_single_trade_usdc": 10000,
    "max_daily_volume_usdc": 100000,
    "max_position_size_usdc": 50000,
    "min_trade_amount_usdc": 1.0
}
```

### AML/KYC Compliance

For large transactions (>$10,000 USD), agents must:
1. Verify wallet ownership via signature
2. Check against sanctions lists
3. Monitor for suspicious patterns
4. File CTR (Currency Transaction Report) if required

### Audit Trail

All transactions are logged to immutable blockchain ledger:

```python
class TransactionLogger:
    async def log_trade(self, trade: Trade):
        event = {
            "timestamp": datetime.now().isoformat(),
            "agent_id": trade.agent_id,
            "asset_in": trade.asset_in,
            "asset_out": trade.asset_out,
            "amount_in": str(trade.amount_in),
            "amount_out": str(trade.amount_out),
            "price": str(trade.price),
            "tx_hash": trade.tx_hash
        }
        
        # Log to database
        await self.db.trades.insert_one(event)
        
        # Emit blockchain event
        await self.contract.functions.logTrade(
            trade.agent_id,
            trade.tx_hash
        ).transact()
```

## 📊 Analytics & Reporting

### Volume Tracking

```python
class VolumeTracker:
    async def get_24h_volume(self, agent_id: str) -> dict:
        """Get 24-hour trading volume for agent"""
        cutoff = datetime.now() - timedelta(hours=24)
        
        trades = await self.db.trades.find({
            "agent_id": agent_id,
            "timestamp": {"$gte": cutoff}
        }).to_list()
        
        return {
            "total_volume_usdc": sum(t["amount_in"] for t in trades),
            "trade_count": len(trades),
            "avg_trade_size": sum(t["amount_in"] for t in trades) / len(trades)
        }
```

## 🔗 Integration with Universal Exchange

The Universal Exchange Apparatus (as presented in the PPT) provides:

1. **Unified Liquidity**: All parcels tap into shared liquidity pools
2. **Cross-Asset Swaps**: Instantly convert between any supported asset
3. **Fair Pricing**: Transparent price discovery via AMM curves
4. **Low Fees**: 0.3% swap fee split between LPs and protocol
5. **Composability**: Integrates with other DeFi protocols

## 📚 Related Pages

- [[Trading-Protocol]] - Trade execution details
- [[Agent-System]] - How agents make trading decisions
- [[API-Reference]] - Market data endpoints

## 🔗 External Resources

- [Circle USDC Docs](https://developers.circle.com/docs)
- [Chainlink Price Feeds](https://docs.chain.link/data-feeds/price-feeds)
- [Uniswap V3 Docs](https://docs.uniswap.org/protocol/introduction)