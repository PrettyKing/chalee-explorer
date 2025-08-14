# 以太坊区块浏览器开发完整指南

## 1. 项目架构设计

### 系统组件
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   前端应用      │    │   后端API       │    │  数据同步服务    │
│  (React/Vue)    │◄──►│  (Node.js)      │◄──►│  (Indexer)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   数据库        │    │  以太坊节点      │
                       │ (PostgreSQL)    │    │   (Geth/Infura) │
                       └─────────────────┘    └─────────────────┘
```

## 2. 技术栈选择

### 后端技术
- **Node.js + Express**: API 服务器
- **Web3.js/Ethers.js**: 以太坊交互库
- **PostgreSQL**: 主数据库（支持复杂查询）
- **Redis**: 缓存层
- **Bull Queue**: 任务队列（处理数据同步）

### 前端技术
- **React + TypeScript**: 用户界面
- **Next.js**: 服务端渲染和路由
- **TailwindCSS**: 样式框架
- **React Query**: 数据获取和缓存

## 3. 数据库设计

### 核心数据表结构

```sql
-- 区块表
CREATE TABLE blocks (
    id BIGSERIAL PRIMARY KEY,
    number BIGINT UNIQUE NOT NULL,
    hash VARCHAR(66) UNIQUE NOT NULL,
    parent_hash VARCHAR(66) NOT NULL,
    nonce VARCHAR(42),
    sha3_uncles VARCHAR(66),
    transactions_root VARCHAR(66),
    state_root VARCHAR(66),
    receipts_root VARCHAR(66),
    miner VARCHAR(42) NOT NULL,
    difficulty NUMERIC(78),
    total_difficulty NUMERIC(78),
    size INTEGER,
    gas_limit BIGINT,
    gas_used BIGINT,
    timestamp INTEGER NOT NULL,
    extra_data TEXT,
    transaction_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- 交易表
CREATE TABLE transactions (
    id BIGSERIAL PRIMARY KEY,
    hash VARCHAR(66) UNIQUE NOT NULL,
    block_number BIGINT NOT NULL,
    block_hash VARCHAR(66) NOT NULL,
    transaction_index INTEGER NOT NULL,
    from_address VARCHAR(42) NOT NULL,
    to_address VARCHAR(42),
    value NUMERIC(78) NOT NULL,
    gas BIGINT NOT NULL,
    gas_price BIGINT NOT NULL,
    gas_used BIGINT,
    nonce BIGINT NOT NULL,
    input TEXT,
    status INTEGER, -- 0: failed, 1: success
    contract_address VARCHAR(42),
    created_at TIMESTAMP DEFAULT NOW(),
    FOREIGN KEY (block_number) REFERENCES blocks(number)
);

-- 地址表（余额跟踪）
CREATE TABLE addresses (
    address VARCHAR(42) PRIMARY KEY,
    balance NUMERIC(78) NOT NULL DEFAULT 0,
    transaction_count BIGINT NOT NULL DEFAULT 0,
    first_seen_block BIGINT,
    last_seen_block BIGINT,
    is_contract BOOLEAN DEFAULT FALSE,
    contract_creator VARCHAR(42),
    created_at TIMESTAMP DEFAULT NOW()
);

-- 内部交易表（合约调用）
CREATE TABLE internal_transactions (
    id BIGSERIAL PRIMARY KEY,
    transaction_hash VARCHAR(66) NOT NULL,
    from_address VARCHAR(42) NOT NULL,
    to_address VARCHAR(42),
    value NUMERIC(78) NOT NULL,
    gas BIGINT,
    gas_used BIGINT,
    input TEXT,
    output TEXT,
    trace_type VARCHAR(20),
    call_type VARCHAR(20),
    FOREIGN KEY (transaction_hash) REFERENCES transactions(hash)
);

-- 事件日志表
CREATE TABLE logs (
    id BIGSERIAL PRIMARY KEY,
    transaction_hash VARCHAR(66) NOT NULL,
    transaction_index INTEGER NOT NULL,
    block_number BIGINT NOT NULL,
    block_hash VARCHAR(66) NOT NULL,
    address VARCHAR(42) NOT NULL,
    data TEXT,
    log_index INTEGER NOT NULL,
    removed BOOLEAN DEFAULT FALSE,
    topics TEXT[], -- PostgreSQL 数组类型
    FOREIGN KEY (transaction_hash) REFERENCES transactions(hash)
);
```

### 索引优化
```sql
-- 性能关键索引
CREATE INDEX idx_blocks_number ON blocks(number DESC);
CREATE INDEX idx_blocks_timestamp ON blocks(timestamp DESC);
CREATE INDEX idx_blocks_miner ON blocks(miner);

CREATE INDEX idx_transactions_block_number ON transactions(block_number DESC);
CREATE INDEX idx_transactions_from_address ON transactions(from_address);
CREATE INDEX idx_transactions_to_address ON transactions(to_address);
CREATE INDEX idx_transactions_hash ON transactions(hash);

CREATE INDEX idx_addresses_balance ON addresses(balance DESC);
CREATE INDEX idx_addresses_transaction_count ON addresses(transaction_count DESC);

CREATE INDEX idx_logs_address ON logs(address);
CREATE INDEX idx_logs_block_number ON logs(block_number);
CREATE INDEX idx_logs_topics ON logs USING GIN(topics);
```

## 4. 数据同步服务（Indexer）

### 核心同步逻辑

```javascript
// indexer.js
const Web3 = require('web3');
const { Pool } = require('pg');

class EthereumIndexer {
    constructor() {
        this.web3 = new Web3(process.env.ETH_NODE_URL);
        this.db = new Pool({
            connectionString: process.env.DATABASE_URL
        });
        this.latestSyncedBlock = 0;
    }

    async start() {
        await this.loadLatestSyncedBlock();
        this.syncLoop();
    }

    async loadLatestSyncedBlock() {
        const result = await this.db.query(
            'SELECT MAX(number) as latest FROM blocks'
        );
        this.latestSyncedBlock = result.rows[0].latest || 0;
    }

    async syncLoop() {
        while (true) {
            try {
                const latestBlock = await this.web3.eth.getBlockNumber();
                
                if (this.latestSyncedBlock < latestBlock) {
                    await this.syncBlock(this.latestSyncedBlock + 1);
                    this.latestSyncedBlock++;
                } else {
                    // 等待新区块
                    await new Promise(resolve => setTimeout(resolve, 10000));
                }
            } catch (error) {
                console.error('Sync error:', error);
                await new Promise(resolve => setTimeout(resolve, 5000));
            }
        }
    }

    async syncBlock(blockNumber) {
        const block = await this.web3.eth.getBlock(blockNumber, true);
        
        const client = await this.db.connect();
        try {
            await client.query('BEGIN');
            
            // 插入区块数据
            await this.insertBlock(client, block);
            
            // 插入交易数据
            for (const tx of block.transactions) {
                await this.insertTransaction(client, tx);
                
                // 获取交易收据和日志
                const receipt = await this.web3.eth.getTransactionReceipt(tx.hash);
                await this.insertTransactionReceipt(client, receipt);
                
                // 更新地址余额
                await this.updateAddressBalance(client, tx.from);
                if (tx.to) {
                    await this.updateAddressBalance(client, tx.to);
                }
            }
            
            await client.query('COMMIT');
            console.log(`Synced block ${blockNumber}`);
        } catch (error) {
            await client.query('ROLLBACK');
            throw error;
        } finally {
            client.release();
        }
    }

    async insertBlock(client, block) {
        const query = `
            INSERT INTO blocks (
                number, hash, parent_hash, nonce, sha3_uncles,
                transactions_root, state_root, receipts_root, miner,
                difficulty, total_difficulty, size, gas_limit, gas_used,
                timestamp, extra_data, transaction_count
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17)
        `;
        
        await client.query(query, [
            block.number, block.hash, block.parentHash, block.nonce,
            block.sha3Uncles, block.transactionsRoot, block.stateRoot,
            block.receiptsRoot, block.miner, block.difficulty,
            block.totalDifficulty, block.size, block.gasLimit,
            block.gasUsed, block.timestamp, block.extraData,
            block.transactions.length
        ]);
    }

    async insertTransaction(client, tx) {
        const query = `
            INSERT INTO transactions (
                hash, block_number, block_hash, transaction_index,
                from_address, to_address, value, gas, gas_price,
                nonce, input
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11)
        `;
        
        await client.query(query, [
            tx.hash, tx.blockNumber, tx.blockHash, tx.transactionIndex,
            tx.from, tx.to, tx.value, tx.gas, tx.gasPrice,
            tx.nonce, tx.input
        ]);
    }

    async updateAddressBalance(client, address) {
        const balance = await this.web3.eth.getBalance(address);
        
        const query = `
            INSERT INTO addresses (address, balance, last_seen_block)
            VALUES ($1, $2, $3)
            ON CONFLICT (address)
            DO UPDATE SET 
                balance = $2,
                last_seen_block = $3,
                transaction_count = addresses.transaction_count + 1
        `;
        
        await client.query(query, [address, balance, this.latestSyncedBlock + 1]);
    }
}

module.exports = EthereumIndexer;
```

## 5. API 服务器

### 主要接口实现

```javascript
// server.js
const express = require('express');
const { Pool } = require('pg');
const Redis = require('redis');

const app = express();
const db = new Pool({ connectionString: process.env.DATABASE_URL });
const redis = Redis.createClient(process.env.REDIS_URL);

// 获取最新区块列表
app.get('/api/blocks', async (req, res) => {
    const { page = 1, limit = 25 } = req.query;
    const offset = (page - 1) * limit;
    
    const cacheKey = `blocks:${page}:${limit}`;
    const cached = await redis.get(cacheKey);
    
    if (cached) {
        return res.json(JSON.parse(cached));
    }
    
    const query = `
        SELECT number, hash, timestamp, miner, gas_used, gas_limit,
               transaction_count, size
        FROM blocks 
        ORDER BY number DESC 
        LIMIT $1 OFFSET $2
    `;
    
    const result = await db.query(query, [limit, offset]);
    
    await redis.setex(cacheKey, 60, JSON.stringify(result.rows));
    res.json(result.rows);
});

// 获取区块详情
app.get('/api/blocks/:identifier', async (req, res) => {
    const { identifier } = req.params;
    const isHash = identifier.startsWith('0x') && identifier.length === 66;
    
    const query = isHash
        ? 'SELECT * FROM blocks WHERE hash = $1'
        : 'SELECT * FROM blocks WHERE number = $1';
    
    const result = await db.query(query, [identifier]);
    
    if (result.rows.length === 0) {
        return res.status(404).json({ error: 'Block not found' });
    }
    
    res.json(result.rows[0]);
});

// 获取区块的交易列表
app.get('/api/blocks/:number/transactions', async (req, res) => {
    const { number } = req.params;
    const { page = 1, limit = 25 } = req.query;
    const offset = (page - 1) * limit;
    
    const query = `
        SELECT hash, from_address, to_address, value, gas, gas_price,
               gas_used, status, transaction_index
        FROM transactions 
        WHERE block_number = $1 
        ORDER BY transaction_index ASC
        LIMIT $2 OFFSET $3
    `;
    
    const result = await db.query(query, [number, limit, offset]);
    res.json(result.rows);
});

// 获取交易详情
app.get('/api/transactions/:hash', async (req, res) => {
    const { hash } = req.params;
    
    const txQuery = `
        SELECT t.*, b.timestamp, b.hash as block_hash
        FROM transactions t
        JOIN blocks b ON t.block_number = b.number
        WHERE t.hash = $1
    `;
    
    const txResult = await db.query(txQuery, [hash]);
    
    if (txResult.rows.length === 0) {
        return res.status(404).json({ error: 'Transaction not found' });
    }
    
    const transaction = txResult.rows[0];
    
    // 获取交易日志
    const logsQuery = 'SELECT * FROM logs WHERE transaction_hash = $1';
    const logsResult = await db.query(logsQuery, [hash]);
    transaction.logs = logsResult.rows;
    
    res.json(transaction);
});

// 获取地址信息
app.get('/api/addresses/:address', async (req, res) => {
    const { address } = req.params;
    
    const addressQuery = 'SELECT * FROM addresses WHERE address = $1';
    const addressResult = await db.query(addressQuery, [address]);
    
    if (addressResult.rows.length === 0) {
        return res.status(404).json({ error: 'Address not found' });
    }
    
    res.json(addressResult.rows[0]);
});

// 获取地址交易历史
app.get('/api/addresses/:address/transactions', async (req, res) => {
    const { address } = req.params;
    const { page = 1, limit = 25 } = req.query;
    const offset = (page - 1) * limit;
    
    const query = `
        SELECT t.*, b.timestamp
        FROM transactions t
        JOIN blocks b ON t.block_number = b.number
        WHERE t.from_address = $1 OR t.to_address = $1
        ORDER BY b.number DESC
        LIMIT $2 OFFSET $3
    `;
    
    const result = await db.query(query, [address, limit, offset]);
    res.json(result.rows);
});

// 搜索功能
app.get('/api/search/:query', async (req, res) => {
    const { query } = req.params;
    
    if (query.length === 66 && query.startsWith('0x')) {
        // 可能是区块哈希或交易哈希
        const blockResult = await db.query('SELECT * FROM blocks WHERE hash = $1', [query]);
        if (blockResult.rows.length > 0) {
            return res.json({ type: 'block', data: blockResult.rows[0] });
        }
        
        const txResult = await db.query('SELECT * FROM transactions WHERE hash = $1', [query]);
        if (txResult.rows.length > 0) {
            return res.json({ type: 'transaction', data: txResult.rows[0] });
        }
    } else if (query.length === 42 && query.startsWith('0x')) {
        // 地址
        const addressResult = await db.query('SELECT * FROM addresses WHERE address = $1', [query]);
        if (addressResult.rows.length > 0) {
            return res.json({ type: 'address', data: addressResult.rows[0] });
        }
    } else if (/^\d+$/.test(query)) {
        // 区块号
        const blockResult = await db.query('SELECT * FROM blocks WHERE number = $1', [query]);
        if (blockResult.rows.length > 0) {
            return res.json({ type: 'block', data: blockResult.rows[0] });
        }
    }
    
    res.status(404).json({ error: 'Not found' });
});

// 网络统计
app.get('/api/stats', async (req, res) => {
    const cacheKey = 'stats:overview';
    const cached = await redis.get(cacheKey);
    
    if (cached) {
        return res.json(JSON.parse(cached));
    }
    
    const queries = await Promise.all([
        db.query('SELECT MAX(number) as latest_block FROM blocks'),
        db.query('SELECT COUNT(*) as total_transactions FROM transactions'),
        db.query('SELECT AVG(gas_price) as avg_gas_price FROM transactions WHERE block_number > (SELECT MAX(number) - 100 FROM blocks)'),
        db.query('SELECT difficulty, gas_limit FROM blocks ORDER BY number DESC LIMIT 1')
    ]);
    
    const stats = {
        latestBlock: queries[0].rows[0].latest_block,
        totalTransactions: queries[1].rows[0].total_transactions,
        avgGasPrice: queries[2].rows[0].avg_gas_price,
        difficulty: queries[3].rows[0].difficulty,
        gasLimit: queries[3].rows[0].gas_limit
    };
    
    await redis.setex(cacheKey, 300, JSON.stringify(stats));
    res.json(stats);
});

app.listen(3000, () => {
    console.log('API server running on port 3000');
});
```

## 6. 前端应用

### 主要页面组件

```typescript
// pages/blocks/index.tsx
import React, { useEffect, useState } from 'react';
import { useQuery } from 'react-query';
import Link from 'next/link';

interface Block {
    number: number;
    hash: string;
    timestamp: number;
    miner: string;
    gas_used: number;
    gas_limit: number;
    transaction_count: number;
    size: number;
}

const BlocksPage: React.FC = () => {
    const [page, setPage] = useState(1);
    
    const { data: blocks, isLoading } = useQuery<Block[]>(
        ['blocks', page],
        () => fetch(`/api/blocks?page=${page}`).then(res => res.json()),
        {
            keepPreviousData: true,
            refetchInterval: 12000 // 每12秒刷新
        }
    );
    
    const formatTimestamp = (timestamp: number) => {
        return new Date(timestamp * 1000).toLocaleString();
    };
    
    const formatGas = (gas: number, limit: number) => {
        const percentage = (gas / limit * 100).toFixed(1);
        return `${gas.toLocaleString()} (${percentage}%)`;
    };
    
    if (isLoading) {
        return <div className="animate-pulse">Loading blocks...</div>;
    }
    
    return (
        <div className="container mx-auto px-4 py-8">
            <h1 className="text-3xl font-bold mb-6">Latest Blocks</h1>
            
            <div className="bg-white shadow-lg rounded-lg overflow-hidden">
                <table className="min-w-full">
                    <thead className="bg-gray-50">
                        <tr>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">
                                Block
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">
                                Age
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">
                                Miner
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">
                                Txns
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">
                                Gas Used
                            </th>
                        </tr>
                    </thead>
                    <tbody className="bg-white divide-y divide-gray-200">
                        {blocks?.map((block) => (
                            <tr key={block.hash} className="hover:bg-gray-50">
                                <td className="px-6 py-4 whitespace-nowrap">
                                    <Link href={`/blocks/${block.number}`}>
                                        <a className="text-blue-600 hover:text-blue-800">
                                            {block.number}
                                        </a>
                                    </Link>
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {formatTimestamp(block.timestamp)}
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap">
                                    <Link href={`/addresses/${block.miner}`}>
                                        <a className="text-blue-600 hover:text-blue-800 font-mono text-sm">
                                            {block.miner.slice(0, 10)}...
                                        </a>
                                    </Link>
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap text-sm">
                                    {block.transaction_count}
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap text-sm">
                                    {formatGas(block.gas_used, block.gas_limit)}
                                </td>
                            </tr>
                        ))}
                    </tbody>
                </table>
            </div>
            
            <div className="mt-6 flex justify-between">
                <button
                    onClick={() => setPage(p => Math.max(1, p - 1))}
                    disabled={page === 1}
                    className="px-4 py-2 bg-blue-500 text-white rounded disabled:bg-gray-300"
                >
                    Previous
                </button>
                <span className="px-4 py-2">Page {page}</span>
                <button
                    onClick={() => setPage(p => p + 1)}
                    className="px-4 py-2 bg-blue-500 text-white rounded"
                >
                    Next
                </button>
            </div>
        </div>
    );
};

export default BlocksPage;
```

## 7. 性能优化策略

### 数据库优化
- 使用连接池管理数据库连接
- 实施分区表（按区块高度分区）
- 定期维护和优化查询
- 使用物化视图缓存复杂统计数据

### 缓存策略
```javascript
// 多层缓存实现
class CacheManager {
    constructor() {
        this.redis = Redis.createClient();
        this.memoryCache = new Map();
    }
    
    async get(key) {
        // 一级缓存：内存
        if (this.memoryCache.has(key)) {
            return this.memoryCache.get(key);
        }
        
        // 二级缓存：Redis
        const redisValue = await this.redis.get(key);
        if (redisValue) {
            const parsed = JSON.parse(redisValue);
            this.memoryCache.set(key, parsed);
            return parsed;
        }
        
        return null;
    }
    
    async set(key, value, ttl = 300) {
        this.memoryCache.set(key, value);
        await this.redis.setex(key, ttl, JSON.stringify(value));
    }
}
```

### 实时更新
```javascript
// WebSocket 实现实时数据推送
const WebSocket = require('ws');

class RealtimeService {
    constructor() {
        this.wss = new WebSocket.Server({ port: 8080 });
        this.clients = new Set();
    }
    
    start() {
        this.wss.on('connection', (ws) => {
            this.clients.add(ws);
            
            ws.on('close', () => {
                this.clients.delete(ws);
            });
        });
    }
    
    broadcastNewBlock(block) {
        const message = JSON.stringify({
            type: 'new_block',
            data: block
        });
        
        this.clients.forEach(client => {
            if (client.readyState === WebSocket.OPEN) {
                client.send(message);
            }
        });
    }
}
```

## 8. 部署配置

### Docker 配置
```dockerfile
# Dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: ethereum_explorer
      POSTGRES_USER: explorer
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"
  
  indexer:
    build: .
    command: node indexer.js
    environment:
      DATABASE_URL: postgres://explorer:password@postgres:5432/ethereum_explorer
      ETH_NODE_URL: https://mainnet.infura.io/v3/YOUR_PROJECT_ID
    depends_on:
      - postgres
      - redis
  
  api:
    build: .
    command: node server.js
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://explorer:password@postgres:5432/ethereum_explorer
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
```

## 9. 监控和运维

### 健康检查
```javascript
// health.js
app.get('/health', async (req, res) => {
    try {
        // 检查数据库连接
        await db.query('SELECT 1');
        
        // 检查Redis连接
        await redis.ping();
        
        // 检查以太坊节点连接
        const blockNumber = await web3.eth.getBlockNumber();
        
        res.json({
            status: 'healthy',
            timestamp: new Date().toISOString(),
            services: {
                database: 'ok',
                redis: 'ok',
                ethereum: 'ok',
                latestBlock: blockNumber
            }
        });
    } catch (error) {
        res.status(503).json({
            status: 'unhealthy',
            error: error.message
        });
    }
});
```

### 日志和指标
```javascript
// 使用 Winston 进行日志记录
const winston = require('winston');

const logger = winston.createLogger({
    level: 'info',
    format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.json()
    ),
    transports: [
        new winston.transports.File({ filename: 'error.log', level: 'error' }),
        new winston.transports.File({ filename: 'combined.log' }),
        new winston.transports.Console()
    ]
});

// 性能指标收集
const prometheus = require('prom-client');

const httpDuration = new prometheus.Histogram({
    name: 'http_request_duration_seconds',
    help: 'Duration of HTTP requests in seconds',
    labelNames: ['method', 'route']
});

const blocksSynced = new prometheus.Counter({
    name: 'blocks_synced_total',
    help: 'Total number of blocks synced'
});
```

这个完整的指南涵盖了以太坊区块浏览器开发的所有关键方面。项目的复杂性主要在于大规模数据的处理和实时同步，建议从简单功能开始，逐步扩展到完整的功能集。