---
description: Observability and monitoring standards with OpenTelemetry, structured logging, and comprehensive system monitoring
globs: ["**/*.ts", "**/*.js"]
alwaysApply: true
---

# Observability and Monitoring Standards

## OpenTelemetry Integration

### Implement comprehensive OpenTelemetry instrumentation
```typescript
// ✅ GOOD: OpenTelemetry setup for NestJS
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-otlp-http';
import { Resource } from '@opentelemetry/resources';
import { SemanticResourceAttributes } from '@opentelemetry/semantic-conventions';

export class OpenTelemetryService {
  private sdk: NodeSDK;
  
  constructor() {
    this.sdk = new NodeSDK({
      resource: new Resource({
        [SemanticResourceAttributes.SERVICE_NAME]: 'blockchain-module',
        [SemanticResourceAttributes.SERVICE_VERSION]: process.env.npm_package_version || '1.0.0',
        [SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: process.env.NODE_ENV || 'development',
      }),
      
      traceExporter: new OTLPTraceExporter({
        url: process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT || 'http://localhost:4318/v1/traces',
      }),
      
      metricExporter: new OTLPMetricExporter({
        url: process.env.OTEL_EXPORTER_OTLP_METRICS_ENDPOINT || 'http://localhost:4318/v1/metrics',
      }),
      
      instrumentations: [
        getNodeAutoInstrumentations({
          '@opentelemetry/instrumentation-fs': { enabled: false },
          '@opentelemetry/instrumentation-net': { enabled: false },
        }),
      ],
    });
  }
  
  start(): void {
    this.sdk.start();
  }
  
  shutdown(): Promise<void> {
    return this.sdk.shutdown();
  }
}
```

### Create custom spans for blockchain operations
```typescript
// ✅ GOOD: Custom blockchain instrumentation
import { trace, context, SpanStatusCode } from '@opentelemetry/api';

export class BlockchainInstrumentation {
  private tracer = trace.getTracer('blockchain-module', '1.0.0');
  
  async instrumentMint<T>(
    params: MintParams,
    operation: (params: MintParams) => Promise<T>
  ): Promise<T> {
    const span = this.tracer.startSpan('blockchain.mint', {
      attributes: {
        'blockchain.operation': 'mint',
        'blockchain.to_address': params.toAddress,
        'blockchain.amount': params.amount.toString(),
        'blockchain.contract_address': params.contractAddress,
      },
    });
    
    try {
      const result = await context.with(trace.setSpan(context.active(), span), async () => {
        return await operation(params);
      });
      
      span.setAttributes({
        'blockchain.transaction_hash': result.txHash,
        'blockchain.gas_used': result.gasUsed.toString(),
        'blockchain.status': 'success',
      });
      
      span.setStatus({ code: SpanStatusCode.OK });
      return result;
    } catch (error) {
      span.setAttributes({
        'blockchain.status': 'error',
        'error.message': error.message,
        'error.type': error.constructor.name,
      });
      
      span.setStatus({ 
        code: SpanStatusCode.ERROR, 
        message: error.message 
      });
      
      throw error;
    } finally {
      span.end();
    }
  }
  
  async instrumentTransfer<T>(
    params: TransferParams,
    operation: (params: TransferParams) => Promise<T>
  ): Promise<T> {
    const span = this.tracer.startSpan('blockchain.transfer', {
      attributes: {
        'blockchain.operation': 'transfer',
        'blockchain.from_address': params.from,
        'blockchain.to_address': params.to,
        'blockchain.amount': params.amount.toString(),
      },
    });
    
    try {
      const result = await context.with(trace.setSpan(context.active(), span), async () => {
        return await operation(params);
      });
      
      span.setAttributes({
        'blockchain.transaction_hash': result.txHash,
        'blockchain.gas_used': result.gasUsed.toString(),
        'blockchain.status': 'success',
      });
      
      span.setStatus({ code: SpanStatusCode.OK });
      return result;
    } catch (error) {
      span.setAttributes({
        'blockchain.status': 'error',
        'error.message': error.message,
        'error.type': error.constructor.name,
      });
      
      span.setStatus({ 
        code: SpanStatusCode.ERROR, 
        message: error.message 
      });
      
      throw error;
    } finally {
      span.end();
    }
  }
}
```

### Implement custom metrics collection
```typescript
// ✅ GOOD: Custom metrics for blockchain operations
import { metrics, Counter, Histogram, Gauge } from '@opentelemetry/api';

export class BlockchainMetrics {
  private meter = metrics.getMeter('blockchain-module', '1.0.0');
  
  private transactionCounter: Counter;
  private transactionDuration: Histogram;
  private gasUsageHistogram: Histogram;
  private activeConnections: Gauge;
  
  constructor() {
    this.transactionCounter = this.meter.createCounter('blockchain_transactions_total', {
      description: 'Total number of blockchain transactions',
    });
    
    this.transactionDuration = this.meter.createHistogram('blockchain_transaction_duration_ms', {
      description: 'Duration of blockchain transactions in milliseconds',
    });
    
    this.gasUsageHistogram = this.meter.createHistogram('blockchain_gas_used', {
      description: 'Gas used in blockchain transactions',
    });
    
    this.activeConnections = this.meter.createGauge('blockchain_active_connections', {
      description: 'Number of active blockchain connections',
    });
  }
  
  recordTransactionSuccess(operation: string, chainId: string, gasUsed: number, duration: number): void {
    this.transactionCounter.add(1, {
      operation,
      chain_id: chainId,
      status: 'success',
    });
    
    this.transactionDuration.record(duration, {
      operation,
      chain_id: chainId,
      status: 'success',
    });
    
    this.gasUsageHistogram.record(gasUsed, {
      operation,
      chain_id: chainId,
    });
  }
  
  recordTransactionFailure(operation: string, chainId: string, error: string, duration: number): void {
    this.transactionCounter.add(1, {
      operation,
      chain_id: chainId,
      status: 'failure',
      error_type: error,
    });
    
    this.transactionDuration.record(duration, {
      operation,
      chain_id: chainId,
      status: 'failure',
    });
  }
  
  updateActiveConnections(count: number): void {
    this.activeConnections.record(count);
  }
}
```

## Structured Logging Interface

### Implement standardized JSON logging
```typescript
// ✅ GOOD: Structured logging service
export interface LogEntry {
  timestamp: string;
  level: 'ERROR' | 'WARN' | 'INFO' | 'DEBUG' | 'TRACE';
  service: string;
  version: string;
  environment: string;
  traceId?: string;
  spanId?: string;
  transactionId?: string;
  userId?: string;
  operation: string;
  message: string;
  context?: Record<string, any>;
  error?: {
    name: string;
    message: string;
    stack?: string;
    code?: string;
  };
  metrics?: {
    gasUsed?: number;
    gasPrice?: number;
    latency?: number;
    blockNumber?: number;
  };
}

export class StructuredLogger {
  private serviceName: string;
  private version: string;
  private environment: string;
  
  constructor(
    serviceName: string = 'blockchain-module',
    version: string = process.env.npm_package_version || '1.0.0',
    environment: string = process.env.NODE_ENV || 'development'
  ) {
    this.serviceName = serviceName;
    this.version = version;
    this.environment = environment;
  }
  
  private createLogEntry(
    level: LogEntry['level'],
    message: string,
    context?: Record<string, any>,
    error?: Error,
    metrics?: LogEntry['metrics']
  ): LogEntry {
    const entry: LogEntry = {
      timestamp: new Date().toISOString(),
      level,
      service: this.serviceName,
      version: this.version,
      environment: this.environment,
      operation: context?.operation || 'unknown',
      message,
    };
    
    // Add trace context if available
    const activeSpan = trace.getActiveSpan();
    if (activeSpan) {
      const spanContext = activeSpan.spanContext();
      entry.traceId = spanContext.traceId;
      entry.spanId = spanContext.spanId;
    }
    
    // Add context
    if (context) {
      entry.context = this.sanitizeContext(context);
    }
    
    // Add error information
    if (error) {
      entry.error = {
        name: error.constructor.name,
        message: error.message,
        stack: process.env.NODE_ENV === 'development' ? error.stack : undefined,
        code: (error as any).code,
      };
    }
    
    // Add metrics
    if (metrics) {
      entry.metrics = metrics;
    }
    
    return entry;
  }
  
  private sanitizeContext(context: Record<string, any>): Record<string, any> {
    const sanitized = { ...context };
    
    // Remove sensitive fields
    const sensitiveFields = ['privateKey', 'password', 'secret', 'token'];
    sensitiveFields.forEach(field => {
      if (sanitized[field]) {
        sanitized[field] = '[REDACTED]';
      }
    });
    
    return sanitized;
  }
  
  info(message: string, context?: Record<string, any>): void {
    const entry = this.createLogEntry('INFO', message, context);
    console.log(JSON.stringify(entry));
  }
  
  error(message: string, error?: Error, context?: Record<string, any>): void {
    const entry = this.createLogEntry('ERROR', message, context, error);
    console.error(JSON.stringify(entry));
  }
  
  warn(message: string, context?: Record<string, any>): void {
    const entry = this.createLogEntry('WARN', message, context);
    console.warn(JSON.stringify(entry));
  }
  
  debug(message: string, context?: Record<string, any>): void {
    const entry = this.createLogEntry('DEBUG', message, context);
    console.debug(JSON.stringify(entry));
  }
}
```

### Implement monitoring interface
```typescript
// ✅ GOOD: Monitoring service interface
export interface IMonitoringService {
  // Metrics
  recordTransactionSuccess(operation: string, chainId: string, gasUsed: number): void;
  recordTransactionFailure(operation: string, chainId: string, error: string): void;
  recordGasEstimation(estimated: number, actual: number): void;
  
  // Logging
  logTransactionStart(transactionId: string, operation: string, params: Record<string, any>): void;
  logTransactionEnd(transactionId: string, status: 'success' | 'failure', result: Record<string, any>): void;
  logError(error: Error, context: Record<string, any>): void;
  
  // Health Checks
  getHealthStatus(): Promise<HealthStatus>;
  getMetrics(): Promise<MetricsSnapshot>;
}

export class MonitoringService implements IMonitoringService {
  constructor(
    private logger: StructuredLogger,
    private metrics: BlockchainMetrics,
    private healthChecker: HealthChecker,
  ) {}
  
  recordTransactionSuccess(operation: string, chainId: string, gasUsed: number): void {
    this.metrics.recordTransactionSuccess(operation, chainId, gasUsed, 0);
  }
  
  recordTransactionFailure(operation: string, chainId: string, error: string): void {
    this.metrics.recordTransactionFailure(operation, chainId, error, 0);
  }
  
  recordGasEstimation(estimated: number, actual: number): void {
    this.metrics.recordGasEstimation(estimated, actual);
  }
  
  logTransactionStart(transactionId: string, operation: string, params: Record<string, any>): void {
    this.logger.info('Transaction started', {
      operation,
      transactionId,
      params: this.sanitizeParams(params),
    });
  }
  
  logTransactionEnd(transactionId: string, status: 'success' | 'failure', result: Record<string, any>): void {
    this.logger.info('Transaction completed', {
      transactionId,
      status,
      result: this.sanitizeResult(result),
    });
  }
  
  logError(error: Error, context: Record<string, any>): void {
    this.logger.error('Operation failed', error, context);
  }
  
  async getHealthStatus(): Promise<HealthStatus> {
    return await this.healthChecker.checkHealth();
  }
  
  async getMetrics(): Promise<MetricsSnapshot> {
    return await this.metrics.getSnapshot();
  }
  
  private sanitizeParams(params: Record<string, any>): Record<string, any> {
    const sanitized = { ...params };
    delete sanitized.privateKey;
    delete sanitized.password;
    return sanitized;
  }
  
  private sanitizeResult(result: Record<string, any>): Record<string, any> {
    const sanitized = { ...result };
    delete sanitized.privateKey;
    delete sanitized.password;
    return sanitized;
  }
}
```

## Health Checks and Monitoring

### Implement comprehensive health checks
```typescript
// ✅ GOOD: Health check service
export interface HealthStatus {
  status: 'healthy' | 'unhealthy' | 'degraded';
  timestamp: string;
  services: Record<string, ServiceHealth>;
  metrics: SystemMetrics;
}

export interface ServiceHealth {
  status: 'healthy' | 'unhealthy' | 'degraded';
  responseTime?: number;
  error?: string;
  lastCheck: string;
}

export class HealthChecker {
  constructor(
    private blockchainService: BlockchainService,
    private databaseService: DatabaseService,
    private cacheService: CacheService,
  ) {}
  
  async checkHealth(): Promise<HealthStatus> {
    const services: Record<string, ServiceHealth> = {};
    
    // Check blockchain service
    services.blockchain = await this.checkBlockchainHealth();
    
    // Check database
    services.database = await this.checkDatabaseHealth();
    
    // Check cache
    services.cache = await this.checkCacheHealth();
    
    // Determine overall status
    const statuses = Object.values(services).map(s => s.status);
    const overallStatus = this.determineOverallStatus(statuses);
    
    return {
      status: overallStatus,
      timestamp: new Date().toISOString(),
      services,
      metrics: await this.getSystemMetrics(),
    };
  }
  
  private async checkBlockchainHealth(): Promise<ServiceHealth> {
    const start = Date.now();
    
    try {
      // Simple health check - get latest block
      await this.blockchainService.getLatestBlock();
      
      return {
        status: 'healthy',
        responseTime: Date.now() - start,
        lastCheck: new Date().toISOString(),
      };
    } catch (error) {
      return {
        status: 'unhealthy',
        error: error.message,
        lastCheck: new Date().toISOString(),
      };
    }
  }
  
  private async checkDatabaseHealth(): Promise<ServiceHealth> {
    const start = Date.now();
    
    try {
      await this.databaseService.ping();
      
      return {
        status: 'healthy',
        responseTime: Date.now() - start,
        lastCheck: new Date().toISOString(),
      };
    } catch (error) {
      return {
        status: 'unhealthy',
        error: error.message,
        lastCheck: new Date().toISOString(),
      };
    }
  }
  
  private async checkCacheHealth(): Promise<ServiceHealth> {
    const start = Date.now();
    
    try {
      await this.cacheService.ping();
      
      return {
        status: 'healthy',
        responseTime: Date.now() - start,
        lastCheck: new Date().toISOString(),
      };
    } catch (error) {
      return {
        status: 'unhealthy',
        error: error.message,
        lastCheck: new Date().toISOString(),
      };
    }
  }
  
  private determineOverallStatus(statuses: string[]): 'healthy' | 'unhealthy' | 'degraded' {
    if (statuses.every(s => s === 'healthy')) {
      return 'healthy';
    }
    
    if (statuses.some(s => s === 'unhealthy')) {
      return 'unhealthy';
    }
    
    return 'degraded';
  }
  
  private async getSystemMetrics(): Promise<SystemMetrics> {
    return {
      memoryUsage: process.memoryUsage(),
      cpuUsage: process.cpuUsage(),
      uptime: process.uptime(),
      timestamp: new Date().toISOString(),
    };
  }
}
```

## Observability Best Practices

### Implement distributed tracing
```typescript
// ✅ GOOD: Distributed tracing setup
export class TracingService {
  private tracer = trace.getTracer('blockchain-module', '1.0.0');
  
  async traceOperation<T>(
    operationName: string,
    operation: () => Promise<T>,
    attributes?: Record<string, any>
  ): Promise<T> {
    const span = this.tracer.startSpan(operationName, {
      attributes: {
        'service.name': 'blockchain-module',
        'service.version': process.env.npm_package_version || '1.0.0',
        ...attributes,
      },
    });
    
    try {
      const result = await context.with(trace.setSpan(context.active(), span), async () => {
        return await operation();
      });
      
      span.setStatus({ code: SpanStatusCode.OK });
      return result;
    } catch (error) {
      span.setStatus({ 
        code: SpanStatusCode.ERROR, 
        message: error.message 
      });
      throw error;
    } finally {
      span.end();
    }
  }
}
```

### Implement error tracking and categorization
```typescript
// ✅ GOOD: Error tracking service
export class ErrorTrackingService {
  private errorCounter: Counter;
  
  constructor() {
    this.errorCounter = metrics.getMeter('blockchain-module').createCounter('errors_total', {
      description: 'Total number of errors by type',
    });
  }
  
  trackError(error: Error, context: Record<string, any>): void {
    const errorType = this.categorizeError(error);
    
    this.errorCounter.add(1, {
      error_type: errorType,
      error_message: error.message,
      service: 'blockchain-module',
    });
    
    // Log error with context
    console.error(JSON.stringify({
      timestamp: new Date().toISOString(),
      level: 'ERROR',
      error: {
        name: error.constructor.name,
        message: error.message,
        stack: error.stack,
      },
      context,
    }));
  }
  
  private categorizeError(error: Error): string {
    if (error.message.includes('insufficient funds')) {
      return 'insufficient_funds';
    }
    
    if (error.message.includes('gas')) {
      return 'gas_related';
    }
    
    if (error.message.includes('network')) {
      return 'network_error';
    }
    
    if (error.message.includes('validation')) {
      return 'validation_error';
    }
    
    return 'unknown';
  }
}
```

## Observability Best Practices Summary

1. **Implement OpenTelemetry** - Use auto-instrumentation and custom spans
2. **Use structured logging** - JSON format with consistent schema
3. **Collect custom metrics** - Track business-specific metrics
4. **Implement health checks** - Monitor all dependencies
5. **Use distributed tracing** - Track requests across services
6. **Categorize errors** - Group errors by type for better analysis
7. **Monitor performance** - Track response times and throughput
8. **Implement alerting** - Set up alerts for critical metrics
9. **Use correlation IDs** - Link related operations
10. **Sanitize sensitive data** - Never log private keys or passwords
11. **Implement sampling** - Reduce trace volume in production
12. **Use proper log levels** - ERROR, WARN, INFO, DEBUG, TRACE
13. **Monitor resource usage** - CPU, memory, disk, network
14. **Implement circuit breakers** - Prevent cascade failures
15. **Regular monitoring reviews** - Analyze metrics and improve
