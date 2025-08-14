# Chalee Explorer - Ethereum Blockchain Explorer

A modern, full-featured Ethereum blockchain explorer built with Node.js, React, and PostgreSQL.

## Features

🔍 **Block Explorer**
- Browse latest blocks with real-time updates
- Detailed block information including gas usage, miner details
- Transaction lists within blocks

📊 **Transaction Analysis**
- Complete transaction details with gas tracking
- Smart contract interaction logs
- Internal transaction traces
- ERC-20 token transfers

👤 **Address Tracking**
- Address balance and transaction history
- Contract verification and source code viewing
- Token holdings and transfers

⚡ **Real-time Data**
- WebSocket connections for live updates
- Gas price tracker with recommendations
- Network statistics and health monitoring

🎯 **Advanced Features**
- MEV analysis and detection
- DeFi protocol integration
- NFT transfer tracking
- Multi-layer caching for performance

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend API   │    │  Data Indexer   │
│  (React/Next)   │◄──►│  (Node.js)      │◄──►│  (Sync Service) │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   PostgreSQL    │    │  Ethereum Node  │
                       │   + Redis       │    │   (Geth/Infura) │
                       └─────────────────┘    └─────────────────┘
```

## Quick Start

### Prerequisites
- Node.js 16+
- PostgreSQL 13+
- Redis 6+
- Ethereum node access (Infura/Alchemy)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/PrettyKing/chalee-explorer.git
cd chalee-explorer
```

2. **Install dependencies**
```bash
# Backend dependencies
cd backend
npm install

# Frontend dependencies
cd ../frontend
npm install
```

3. **Setup environment variables**
```bash
# Backend (.env)
DATABASE_URL=postgresql://user:password@localhost:5432/chalee_explorer
REDIS_URL=redis://localhost:6379
ETH_NODE_URL=https://mainnet.infura.io/v3/YOUR_PROJECT_ID
PORT=3000

# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_WS_URL=ws://localhost:8080
```

4. **Setup database**
```bash
cd backend
npm run migrate
```

5. **Start services**
```bash
# Terminal 1: Start indexer
cd backend
npm run indexer

# Terminal 2: Start API server
cd backend
npm run server

# Terminal 3: Start frontend
cd frontend
npm run dev
```

### Using Docker

```bash
docker-compose up -d
```

## Technology Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Web3.js** - Ethereum interaction
- **PostgreSQL** - Primary database
- **Redis** - Caching layer
- **Bull** - Job queue for data processing

### Frontend
- **React 18** - UI library
- **Next.js 13** - Full-stack framework
- **TypeScript** - Type safety
- **TailwindCSS** - Styling
- **React Query** - Data fetching and caching

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Made with ❤️ by the Chalee Explorer team**