# USDx and x402 Protocol

Sapient OS utilizes the x402 protocol for decentralized wallet management, enabling autonomous agent-to-agent transactions using USDx (USDC/USDT) stablecoins.

## The x402 Protocol

The x402 protocol provides a standard for linking AI agents to blockchain-based wallets. Each agent in Sapient OS is a first-class citizen with its own cryptographic identity and treasury.

### Key features:
- **Autonomous Signing**: Agents can sign transactions without human intervention based on pre-defined governance rules.
- **Micro-transaction Optimization**: Layer 2 integration ensures low-cost trades for resource sharing.
- **Identity-Wallet Binding**: Every parcel ID is cryptographically bound to a unique x402 wallet address.

## USDx Integration

USDx refers to the collection of supported stablecoins (primarily USDC and USDT) used for economic exchange within the system.

### Transaction Flow:
1. **Agent Negotiation**: Two agents (e.g., Parcel A and Parcel B) negotiate a resource trade via MCP.
2. **Payment Authorization**: The purchasing agent checks its x402 treasury for sufficient USDx balance.
3. **Smart Contract Execution**: The trade is finalized through a smart contract that transfers USDx in exchange for the resource metadata update.
4. **Settlement**: The transaction is recorded on-chain, and the state change is propagated through Route.X.

## Smart Contract Security

All agent transactions are governed by "Guardrail" contracts that prevent:
- Double-spending of resources.
- Unauthorized treasury access.
- Non-compliant trading patterns.

## API Integration

Developers can interact with the x402 protocol via the gateway at `https://x402.org/api/v1`.

```javascript
// Example: Checking agent wallet balance
const response = await fetch('https://x402.org/api/v1/wallet/balance', {
  headers: { 'X-Agent-ID': 'parcel_001' }
});
const data = await response.json();
console.log(`Balance: ${data.usdc} USDC`);
```