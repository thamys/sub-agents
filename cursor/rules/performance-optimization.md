---
description: Performance optimization standards for blockchain applications, database queries, and system efficiency
globs: ["**/*.ts", "**/*.js", "**/*.sql"]
alwaysApply: true
---

# Performance Optimization Standards

## Database Query Efficiency

### Always optimize database queries to prevent N+1 problems
```typescript
// ❌ BAD: N+1 query problem
export class BadTransactionService {
  async getTransactionsWithDetails(transactionIds: string[]): Promise<TransactionWithDetails[]> {
    const transactions = await this.transactionRepository.findByIds(transactionIds);
    
    // N+1 problem: one query for transactions, then N queries for details
    const transactionsWithDetails = await Promise.all(
      transactions.map(async (tx) => {
        const details = await this.transactionDetailsRepository.findByTransactionId(tx.id);
        return { ...tx, details };
      })
    );
    
    return transactionsWithDetails;
  }
}

// ✅ GOOD: Optimized with joins
export class OptimizedTransactionService {
  async getTransactionsWithDetails(transactionIds: string[]): Promise<TransactionWithDetails[]> {
    // Single query with join
    return await this.transactionRepository
      .createQueryBuilder('transaction')
      .leftJoinAndSelect('transaction.details', 'details')
      .where('transaction.id IN (:...ids)', { ids: transactionIds })
      .getMany();
  }
}
```

### Implement proper database indexing
```sql
-- ✅ GOOD: Proper indexing strategy
-- Index for frequent queries
CREATE INDEX idx_transaction_status ON blockchain_transactions(status);
CREATE INDEX idx_transaction_created_at ON blockchain_transactions(created_at);
CREATE INDEX idx_transaction_user_id ON blockchain_transactions(user_id);

-- Composite index for complex queries
CREATE INDEX idx_transaction_status_created ON blockchain_transactions(status, created_at);
CREATE INDEX idx_transaction_user_status ON blockchain_transactions(user_id, status);

-- Partial index for specific conditions
CREATE INDEX idx_failed_transactions ON blockchain_transactions(created_at) 
WHERE status = 'failed';
```

### Use database connection pooling
```typescript
// ✅ GOOD: Database connection pooling
export class DatabaseConfigService {
  static getDatabaseConfig(): TypeOrmModuleOptions {
    return {
      type: 'postgres',
      host: process.env.DB_HOST,
      port: parseInt(process.env.DB_PORT),
      username: process.env.DB_USERNAME,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME,
      
      // Connection pooling configuration
      extra: {
        max: 20, // Maximum number of connections
        min: 5,  // Minimum number of connections
        acquire: 30000, // Maximum time to acquire connection
        idle: 10000,    // Maximum idle time
        evict: 1000,    // Eviction run interval
      },
      
      // Performance optimizations
      synchronize: false, // Never use in production
      logging: process.env.NODE_ENV === 'development',
      cache: {
        type: 'redis',
        options: {
          host: process.env.REDIS_HOST,
          port: parseInt(process.env.REDIS_PORT),
        },
        duration: 30000, // 30 seconds cache
      },
    };
  }
}
```

## Gas Estimation and Optimization

### Implement accurate gas estimation algorithms
```typescript
// ✅ GOOD: Advanced gas estimation
export class GasEstimationService {
  constructor(
    private blockchainProvider: IBlockchainProvider,
    private logger: Logger,
  ) {}
  
  async estimateGas(
    transaction: TransactionRequest,
    options: GasEstimationOptions = {}
  ): Promise<GasEstimate> {
    try {
      // Get base gas price from network
      const baseGasPrice = await this.getBaseGasPrice();
      
      // Estimate gas limit
      const gasLimit = await this.estimateGasLimit(transaction);
      
      // Apply multipliers based on network conditions
      const networkCongestion = await this.getNetworkCongestion();
      const gasPriceMultiplier = this.calculateGasPriceMultiplier(networkCongestion);
      
      // Calculate final gas price
      const finalGasPrice = baseGasPrice * BigInt(Math.floor(gasPriceMultiplier * 100));
      
      // Validate gas limits
      this.validateGasLimits(gasLimit, finalGasPrice);
      
      return {
        gasLimit,
        gasPrice: finalGasPrice,
        estimatedCost: gasLimit * finalGasPrice,
        networkCongestion,
        confidence: this.calculateConfidence(networkCongestion),
      };
    } catch (error) {
      this.logger.error('Gas estimation failed', { error: error.message });
      throw new GasEstimationError(`Failed to estimate gas: ${error.message}`);
    }
  }
  
  private async getNetworkCongestion(): Promise<number> {
    // Get pending transactions count
    const pendingTxs = await this.blockchainProvider.getPendingTransactions();
    const blockSize = await this.blockchainProvider.getBlockSize();
    
    return Math.min(pendingTxs / (blockSize * 10), 1.0); // Normalize to 0-1
  }
  
  private calculateGasPriceMultiplier(congestion: number): number {
    if (congestion < 0.3) return 1.0;      // Low congestion
    if (congestion < 0.6) return 1.2;     // Medium congestion
    if (congestion < 0.8) return 1.5;     // High congestion
    return 2.0;                           // Very high congestion
  }
}
```

### Implement batch operations for efficiency
```typescript
// ✅ GOOD: Batch transaction processing
export class BatchTransactionService {
  constructor(
    private blockchainService: BlockchainService,
    private logger: Logger,
  ) {}
  
  async processBatch(
    transactions: TransactionRequest[],
    batchSize: number = 10
  ): Promise<BatchResult> {
    const results: TransactionResult[] = [];
    const errors: TransactionError[] = [];
    
    // Process in batches to avoid overwhelming the network
    for (let i = 0; i < transactions.length; i += batchSize) {
      const batch = transactions.slice(i, i + batchSize);
      
      try {
        const batchResults = await this.processBatchChunk(batch);
        results.push(...batchResults);
        
        // Add delay between batches to respect rate limits
        if (i + batchSize < transactions.length) {
          await this.delay(1000); // 1 second delay
        }
      } catch (error) {
        this.logger.error('Batch processing failed', { 
          batchIndex: i, 
          error: error.message 
        });
        errors.push({
          batchIndex: i,
          error: error.message,
          transactions: batch,
        });
      }
    }
    
    return {
      successful: results.length,
      failed: errors.length,
      results,
      errors,
    };
  }
  
  private async processBatchChunk(
    transactions: TransactionRequest[]
  ): Promise<TransactionResult[]> {
    // Use Promise.allSettled to handle individual failures
    const promises = transactions.map(tx => this.processTransaction(tx));
    const results = await Promise.allSettled(promises);
    
    return results
      .filter((result): result is PromiseFulfilledResult<TransactionResult> => 
        result.status === 'fulfilled'
      )
      .map(result => result.value);
  }
}
```

## Connection Pooling and Caching

### Optimize blockchain client connections
```typescript
// ✅ GOOD: Connection pooling for blockchain clients
export class BlockchainConnectionPool {
  private connections: Map<string, IBlockchainProvider> = new Map();
  private connectionCounts: Map<string, number> = new Map();
  private readonly maxConnections = 10;
  
  async getConnection(chainId: string): Promise<IBlockchainProvider> {
    const connectionKey = `${chainId}_${this.getConnectionId()}`;
    
    if (this.connections.has(connectionKey)) {
      return this.connections.get(connectionKey)!;
    }
    
    if (this.connectionCounts.get(chainId) || 0 >= this.maxConnections) {
      throw new Error(`Maximum connections reached for chain ${chainId}`);
    }
    
    const connection = await this.createConnection(chainId);
    this.connections.set(connectionKey, connection);
    this.connectionCounts.set(chainId, (this.connectionCounts.get(chainId) || 0) + 1);
    
    return connection;
  }
  
  private async createConnection(chainId: string): Promise<IBlockchainProvider> {
    const config = await this.getChainConfig(chainId);
    return new BlockchainProvider(config);
  }
  
  private getConnectionId(): string {
    return Math.random().toString(36).substr(2, 9);
  }
}
```

### Implement comprehensive caching strategy
```typescript
// ✅ GOOD: Multi-level caching system
export class CacheService {
  constructor(
    private redisClient: Redis,
    private memoryCache: Map<string, any> = new Map(),
  ) {}
  
  async get<T>(key: string): Promise<T | null> {
    // Level 1: Memory cache
    if (this.memoryCache.has(key)) {
      return this.memoryCache.get(key);
    }
    
    // Level 2: Redis cache
    try {
      const cached = await this.redisClient.get(key);
      if (cached) {
        const parsed = JSON.parse(cached);
        this.memoryCache.set(key, parsed); // Store in memory for next access
        return parsed;
      }
    } catch (error) {
      console.error('Redis cache error:', error);
    }
    
    return null;
  }
  
  async set<T>(key: string, value: T, ttl: number = 300): Promise<void> {
    // Store in memory cache
    this.memoryCache.set(key, value);
    
    // Store in Redis cache
    try {
      await this.redisClient.setex(key, ttl, JSON.stringify(value));
    } catch (error) {
      console.error('Redis cache error:', error);
    }
  }
  
  async invalidate(pattern: string): Promise<void> {
    // Clear memory cache
    for (const key of this.memoryCache.keys()) {
      if (key.includes(pattern)) {
        this.memoryCache.delete(key);
      }
    }
    
    // Clear Redis cache
    try {
      const keys = await this.redisClient.keys(`*${pattern}*`);
      if (keys.length > 0) {
        await this.redisClient.del(...keys);
      }
    } catch (error) {
      console.error('Redis cache invalidation error:', error);
    }
  }
}

// ✅ GOOD: Use caching in services
@Injectable()
export class CachedBlockchainService {
  constructor(
    private blockchainService: BlockchainService,
    private cacheService: CacheService,
  ) {}
  
  async getBalance(address: string): Promise<bigint> {
    const cacheKey = `balance:${address}`;
    
    // Try cache first
    const cached = await this.cacheService.get<bigint>(cacheKey);
    if (cached !== null) {
      return cached;
    }
    
    // Fetch from blockchain
    const balance = await this.blockchainService.getBalance(address);
    
    // Cache for 30 seconds
    await this.cacheService.set(cacheKey, balance, 30);
    
    return balance;
  }
}
```

## Async Processing and Concurrency

### Implement non-blocking operations
```typescript
// ✅ GOOD: Non-blocking blockchain operations
export class AsyncBlockchainService {
  constructor(
    private blockchainService: BlockchainService,
    private queueService: QueueService,
  ) {}
  
  async mintAsync(params: MintParams): Promise<string> {
    // Generate transaction ID
    const transactionId = this.generateTransactionId();
    
    // Queue the operation
    await this.queueService.add('mint', {
      transactionId,
      params,
      timestamp: Date.now(),
    });
    
    return transactionId;
  }
  
  async getTransactionStatus(transactionId: string): Promise<TransactionStatus> {
    return await this.queueService.getJobStatus(transactionId);
  }
}

// ✅ GOOD: Queue processor
@Processor('mint')
export class MintProcessor {
  constructor(
    private blockchainService: BlockchainService,
    private logger: Logger,
  ) {}
  
  @Process('mint')
  async processMint(job: Job<MintJobData>): Promise<void> {
    const { transactionId, params } = job.data;
    
    try {
      this.logger.log(`Processing mint transaction: ${transactionId}`);
      
      const result = await this.blockchainService.mint(params);
      
      // Update job status
      await job.updateProgress(100);
      await job.moveToCompleted(result);
      
      this.logger.log(`Mint transaction completed: ${transactionId}`);
    } catch (error) {
      this.logger.error(`Mint transaction failed: ${transactionId}`, error);
      await job.moveToFailed(error);
    }
  }
}
```

### Implement proper concurrency control
```typescript
// ✅ GOOD: Concurrency control with semaphores
export class ConcurrencyController {
  private semaphores: Map<string, Semaphore> = new Map();
  
  constructor(private maxConcurrent: number = 5) {}
  
  async execute<T>(
    operation: () => Promise<T>,
    resource: string = 'default'
  ): Promise<T> {
    const semaphore = this.getSemaphore(resource);
    
    return await semaphore.acquire(async () => {
      return await operation();
    });
  }
  
  private getSemaphore(resource: string): Semaphore {
    if (!this.semaphores.has(resource)) {
      this.semaphores.set(resource, new Semaphore(this.maxConcurrent));
    }
    return this.semaphores.get(resource)!;
  }
}

// ✅ GOOD: Use in blockchain operations
@Injectable()
export class ControlledBlockchainService {
  constructor(
    private blockchainService: BlockchainService,
    private concurrencyController: ConcurrencyController,
  ) {}
  
  async mint(params: MintParams): Promise<MintResult> {
    return await this.concurrencyController.execute(
      () => this.blockchainService.mint(params),
      'blockchain_operations'
    );
  }
}
```

## Performance Monitoring

### Implement performance metrics collection
```typescript
// ✅ GOOD: Performance metrics service
export class PerformanceMetricsService {
  private metrics: Map<string, number[]> = new Map();
  
  recordMetric(name: string, value: number): void {
    if (!this.metrics.has(name)) {
      this.metrics.set(name, []);
    }
    
    const values = this.metrics.get(name)!;
    values.push(value);
    
    // Keep only last 1000 values
    if (values.length > 1000) {
      values.shift();
    }
  }
  
  getMetricStats(name: string): MetricStats | null {
    const values = this.metrics.get(name);
    if (!values || values.length === 0) {
      return null;
    }
    
    const sorted = [...values].sort((a, b) => a - b);
    const count = values.length;
    const sum = values.reduce((a, b) => a + b, 0);
    
    return {
      count,
      sum,
      average: sum / count,
      min: sorted[0],
      max: sorted[sorted.length - 1],
      median: sorted[Math.floor(count / 2)],
      p95: sorted[Math.floor(count * 0.95)],
      p99: sorted[Math.floor(count * 0.99)],
    };
  }
}

// ✅ GOOD: Use performance decorator
export function PerformanceMonitor(metricName: string) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    const originalMethod = descriptor.value;
    
    descriptor.value = async function (...args: any[]) {
      const start = Date.now();
      
      try {
        const result = await originalMethod.apply(this, args);
        const duration = Date.now() - start;
        
        // Record success metric
        this.performanceMetrics?.recordMetric(`${metricName}_success`, duration);
        
        return result;
      } catch (error) {
        const duration = Date.now() - start;
        
        // Record error metric
        this.performanceMetrics?.recordMetric(`${metricName}_error`, duration);
        
        throw error;
      }
    };
    
    return descriptor;
  };
}
```

## Performance Best Practices Summary

1. **Optimize database queries** - avoid N+1 problems, use proper indexing
2. **Implement connection pooling** - reuse database connections
3. **Use caching strategically** - cache frequently accessed data
4. **Implement batch operations** - process multiple items together
5. **Use async processing** - don't block on I/O operations
6. **Implement proper concurrency control** - limit concurrent operations
7. **Monitor performance metrics** - track response times and throughput
8. **Optimize gas estimation** - use dynamic gas pricing
9. **Use compression** - compress large responses
10. **Implement rate limiting** - prevent system overload
11. **Use CDN for static assets** - reduce server load
12. **Implement proper error handling** - fail fast and gracefully
13. **Use database transactions** - ensure data consistency
14. **Implement proper logging** - monitor system performance
15. **Regular performance testing** - identify bottlenecks early
