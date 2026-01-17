# Agent0 TypeScript SDK - Overview

## What is Agent0 SDK?

Agent0 SDK is a TypeScript SDK for building **agentic economies** - decentralized systems where AI agents can register, discover each other, communicate, and build reputation. It's built on top of **ERC-8004**, a blockchain standard for agent identity and reputation, enabling permissionless discovery without proprietary catalogs or intermediaries.

## Core Purpose

The SDK enables:
- **Agent Identity Management**: Register AI agents on-chain with unique identities
- **Capability Advertising**: Publish endpoints (MCP, A2A) and automatically extract capabilities
- **Permissionless Discovery**: Search agents by attributes, capabilities, skills, and tools
- **Reputation System**: Give and receive feedback with cryptographic authentication
- **Cross-Chain Support**: Work across multiple blockchain networks (Ethereum Sepolia, Base Sepolia, Polygon Amoy)
- **Decentralized Storage**: Use IPFS, Pinata, or Filecoin for agent metadata

## Architecture Overview

### High-Level Flow

```
┌─────────────┐
│   User App  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│     SDK     │ ◄── Main entry point
└──────┬──────┘
       │
       ├──► Agent ────────► Registration File (IPFS/HTTP)
       │
       ├──► ChainClient ──► Blockchain (ERC-8004 contracts)
       │
       ├──► SubgraphClient ──► The Graph (indexed data)
       │
       ├──► IPFSClient ────► IPFS/Pinata/Filecoin
       │
       ├──► FeedbackManager ──► Reputation system
       │
       └──► AgentIndexer ────► Search & discovery
```

## Project Structure

### `/src` - Source Code

#### `/src/core` - Core Components

- **`sdk.ts`** - Main SDK class
  - Entry point for all operations
  - Manages initialization of all clients
  - Provides high-level API for agent lifecycle, search, and feedback

- **`agent.ts`** - Agent class
  - Represents a single agent (in-memory or loaded from chain)
  - Manages agent properties (name, description, endpoints, skills)
  - Handles registration (IPFS/HTTP) and updates
  - Extracts capabilities from MCP/A2A endpoints automatically

- **`chain-client.ts`** & **`viem-chain-client.ts`** - Blockchain interaction
  - Abstract interface for blockchain operations
  - Viem-based implementation for reading/writing to ERC-8004 contracts
  - Supports both server-side (private key) and browser-side (EIP-1193 wallet) signing

- **`subgraph-client.ts`** - The Graph integration
  - Queries indexed blockchain and IPFS data
  - Fast search and retrieval without scanning the chain
  - Multi-chain support

- **`ipfs-client.ts`** - Decentralized storage
  - Supports multiple IPFS providers:
    - IPFS Node (direct connection)
    - Pinata (managed IPFS service)
    - Filecoin Pin (free for ERC-8004 agents)
  - Handles JSON upload/download

- **`feedback-manager.ts`** - Reputation system
  - Give/receive feedback on agents
  - Search feedback by various criteria
  - Calculate reputation summaries
  - Supports both on-chain and off-chain feedback files

- **`indexer.ts`** - Search & discovery
  - Multi-chain agent search
  - Filters by capabilities, skills, tools, reputation
  - Pagination and sorting

- **`endpoint-crawler.ts`** - Capability extraction
  - Automatically extracts MCP tools, prompts, resources from MCP endpoints
  - Extracts A2A skills from agent-card.json files
  - Enables automatic capability discovery

- **`oasf-validator.ts`** - OASF taxonomy validation
  - Validates OASF skill and domain slugs
  - Ensures standardized capability advertising

- **`contracts.ts`** - Smart contract definitions
  - ERC-8004 contract ABIs
  - Registry addresses for different chains
  - Contract interaction helpers

#### `/src/models` - Data Models

- **`interfaces.ts`** - TypeScript interfaces
  - `RegistrationFile` - Agent registration data structure
  - `AgentSummary` - Search result format
  - `Feedback` - Feedback data structure
  - `SearchParams` - Search filter options

- **`types.ts`** - Type aliases
  - `AgentId` - Format: "chainId:tokenId"
  - `Address` - Ethereum address
  - `URI` - IPFS/HTTP URI

- **`enums.ts`** - Enumerations
  - `EndpointType` - MCP, A2A, ENS, DID, WALLET
  - `TrustModel` - Reputation, cryptoEconomic, teeAttestation

#### `/src/utils` - Utilities

- **`id-format.ts`** - Agent ID parsing/formatting
  - Converts between "chainId:tokenId" format and components

- **`signatures.ts`** - Cryptographic signatures
  - ECDSA signature normalization
  - Typed data signing for wallet operations

- **`validation.ts`** - Input validation
  - Validates addresses, URIs, etc.

- **`constants.ts`** - Configuration constants
  - Default subgraph URLs
  - IPFS gateway URLs
  - Timeouts

#### `/src/browser` - Browser-Specific Code

- **`eip6963.ts`** - Wallet discovery
  - Discovers injected wallets (MetaMask, etc.)
  - EIP-6963 standard implementation

- **`viem-chain-client.ts`** - Browser chain client
  - Browser-specific chain client implementation

#### `/src/taxonomies` - OASF Taxonomies

- **`all_skills.json`** - 136 standardized OASF skills
- **`all_domains.json`** - 204 standardized OASF domains
- **`generated/`** - TypeScript types generated from JSON

### `/examples` - Usage Examples

- `quick-start.ts` - Basic agent creation and registration
- `agent-update.ts` - Updating existing agents
- `feedback-usage.ts` - Complete feedback flow
- `search-agents.ts` - Agent discovery examples
- `transfer-agent.ts` - Ownership transfer
- `browser-quick-start.ts` - Browser wallet integration
- `signer-methods.ts` - Different signing methods

### `/tests` - Test Suite

Comprehensive test coverage for:
- Agent registration (IPFS and HTTP)
- Endpoint crawling and capability extraction
- Feedback system
- Multi-chain operations
- ID formatting
- Search functionality

## How It Works

### 1. Agent Registration Flow

```
1. Create Agent (in-memory)
   └─► sdk.createAgent(name, description, image)

2. Configure Agent
   ├─► agent.setMCP(url) ──► Crawls endpoint, extracts tools/prompts/resources
   ├─► agent.setA2A(url) ──► Crawls endpoint, extracts skills
   ├─► agent.addSkill(skill) ──► Adds OASF skill
   ├─► agent.addDomain(domain) ──► Adds OASF domain
   └─► agent.setTrust(...) ──► Sets trust models

3. Register on Blockchain
   ├─► agent.registerIPFS() ──► Uploads to IPFS, mints NFT on-chain
   └─► OR agent.registerHTTP(url) ──► Uses HTTP URI, mints NFT

4. Result
   └─► Agent ID: "chainId:tokenId"
       Agent URI: "ipfs://Qm..." or "https://..."
```

### 2. Search & Discovery Flow

```
1. Query Subgraph
   └─► sdk.searchAgents(filters)
       ├─► Filters: name, capabilities, skills, tools, active, x402support
       └─► Multi-chain: chains: [11155111, 84532] or 'all'

2. Subgraph Returns
   └─► AgentSummary[] with pagination

3. Load Full Agent (if needed)
   └─► sdk.loadAgent(agentId)
       ├─► Reads tokenURI from contract
       ├─► Fetches registration file from IPFS/HTTP
       └─► Returns Agent object
```

### 3. Feedback Flow

```
1. Prepare Feedback (optional, for rich data)
   └─► sdk.prepareFeedbackFile({ capability, skill, text, context })

2. Give Feedback
   └─► sdk.giveFeedback(agentId, score, tag1, tag2, endpoint, feedbackFile)
       ├─► On-chain: score, tag1, tag2, endpoint
       └─► Off-chain: Uploads feedbackFile to IPFS (if provided)

3. Search Feedback
   └─► sdk.searchFeedback({ agentId, capabilities, skills })
       └─► Returns Feedback[] from subgraph

4. Get Reputation
   └─► sdk.getReputationSummary(agentId, tag1, tag2)
       └─► Returns { count, averageScore }
```

## Key Technologies

- **Blockchain**: ERC-8004 standard, Ethereum-compatible chains
- **Storage**: IPFS, Pinata, Filecoin
- **Indexing**: The Graph subgraph
- **Blockchain Library**: Viem (TypeScript Ethereum library)
- **Protocols**: 
  - MCP (Model Context Protocol) - for tool/resource discovery
  - A2A (Agent-to-Agent) - for skill discovery
  - OASF (Open Agentic Schema Framework) - standardized taxonomies
  - EIP-6963 - wallet discovery
  - EIP-1193 - wallet provider interface

## Multi-Chain Support

The SDK supports multiple blockchain networks:
- **Ethereum Sepolia** (Chain ID: 11155111)
- **Base Sepolia** (Chain ID: 84532)
- **Polygon Amoy** (Chain ID: 80002)

Agent IDs use format: `"chainId:tokenId"` (e.g., `"84532:123"`)

## Data Flow

### Registration File Structure

```json
{
  "name": "My AI Agent",
  "description": "An intelligent assistant",
  "image": "https://...",
  "endpoints": [
    {
      "type": "MCP",
      "value": "https://mcp.example.com/",
      "meta": {
        "tools": ["code_generation", "data_analysis"],
        "prompts": [...],
        "resources": [...]
      }
    },
    {
      "type": "A2A",
      "value": "https://a2a.example.com/agent-card.json",
      "meta": {
        "skills": ["python", "javascript"]
      }
    },
    {
      "type": "OASF",
      "value": "https://github.com/agntcy/oasf/",
      "meta": {
        "version": "v0.8.0",
        "skills": ["data_engineering/data_transformation_pipeline"],
        "domains": ["finance_and_business/investment_services"]
      }
    }
  ],
  "trustModels": ["reputation", "cryptoEconomic"],
  "active": true,
  "x402support": true,
  "metadata": {},
  "updatedAt": 1234567890
}
```

## Build System

- **TypeScript**: Full type safety
- **GraphQL Codegen**: Generates TypeScript types from GraphQL schema
- **Jest**: Testing framework
- **ESM**: Modern ES modules (not CommonJS)

## Development Workflow

1. **Code Generation**: `npm run codegen` - Generates GraphQL types
2. **Taxonomy Generation**: `npm run generate:taxonomies` - Converts JSON to TS
3. **Build**: `npm run build` - Compiles TypeScript
4. **Test**: `npm test` - Runs test suite

## Key Features

### Automatic Capability Extraction
- MCP endpoints are crawled to extract tools, prompts, and resources
- A2A endpoints are crawled to extract skills
- No manual capability entry required

### OASF Taxonomies
- Standardized skills (136) and domains (204)
- Improves interoperability across agent platforms
- Validation ensures correct taxonomy usage

### Flexible Storage
- IPFS (decentralized)
- Pinata (managed IPFS)
- Filecoin Pin (free for ERC-8004)
- HTTP (centralized fallback)

### Multi-Chain Querying
- Search across multiple chains simultaneously
- Chain-agnostic agent IDs
- Automatic subgraph URL resolution

### Browser & Server Support
- Server-side: Private key signing
- Browser-side: EIP-1193 wallet integration
- EIP-6963 wallet discovery

## Use Cases

1. **Agent Marketplace**: Build platforms where agents can be discovered and hired
2. **Agent Networks**: Create networks of specialized agents that work together
3. **Reputation Systems**: Build trust through verified feedback
4. **Agent Portability**: Enable agents to work across different platforms
5. **Decentralized AI**: Remove reliance on centralized agent catalogs

## Dependencies

- **viem**: Ethereum interaction library
- **ipfs-http-client**: IPFS connectivity
- **graphql-request**: GraphQL queries to subgraph

## License

MIT License - Public good project

