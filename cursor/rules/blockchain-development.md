---
description: Blockchain development standards and best practices for Web3 integration
globs: ["**/*.ts", "**/*.js", "**/*.sol"]
alwaysApply: true
---

# Blockchain Development Standards

## Gas Optimization Rules

### Always optimize gas usage in smart contract interactions
```typescript
// ❌ BAD: Inefficient gas usage
const tx = await contract.mint(to, amount, { gasLimit: 500000 });

// ✅ GOOD: Dynamic gas estimation
const gasEstimate = await contract.estimateGas.mint(to, amount);
const tx = await contract.mint(to, amount, { 
  gasLimit: gasEstimate.mul(120).div(100) // 20% buffer
});
```

### Implement gas price strategies
```typescript
// ✅ GOOD: Configurable gas strategies
interface GasStrategy {
  calculateGasPrice(networkCongestion: number): Promise<bigint>;
}

class DynamicGasStrategy implements GasStrategy {
  async calculateGasPrice(congestion: number): Promise<bigint> {
    const basePrice = await this.getBaseGasPrice();
    const multiplier = congestion > 0.8 ? 1.5 : 1.0;
    return basePrice * BigInt(Math.floor(multiplier * 100));
  }
}
```

## Transaction Security Patterns

### Always validate blockchain addresses
```typescript
// ✅ GOOD: Address validation
function isValidAddress(address: string): boolean {
  return /^0x[a-fA-F0-9]{40}$/.test(address);
}

// ✅ GOOD: Address validation with checksum
import { isAddress } from 'ethers';
function validateAddress(address: string): string {
  if (!isAddress(address)) {
    throw new Error(`Invalid address: ${address}`);
  }
  return address;
}
```

### Implement secure transaction signing
```typescript
// ✅ GOOD: Secure signing with proper error handling
class SecureSigner {
  async signTransaction(transaction: TransactionRequest): Promise<string> {
    try {
      // Validate transaction before signing
      this.validateTransaction(transaction);
      
      // Sign with proper error handling
      const signature = await this.wallet.signTransaction(transaction);
      
      // Log signing event (without sensitive data)
      this.logger.info('Transaction signed', {
        to: transaction.to,
        value: transaction.value?.toString(),
        gasLimit: transaction.gasLimit?.toString()
      });
      
      return signature;
    } catch (error) {
      this.logger.error('Transaction signing failed', { error: error.message });
      throw new Error(`Signing failed: ${error.message}`);
    }
  }
}
```

## Wallet Integration Standards

### Implement pluggable wallet providers
```typescript
// ✅ GOOD: Wallet provider interface
interface IWalletProvider {
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  signTransaction(tx: TransactionRequest): Promise<string>;
  getAddress(): Promise<string>;
  isConnected(): boolean;
}

// ✅ GOOD: MetaMask implementation
class MetaMaskProvider implements IWalletProvider {
  private provider: any;
  
  async connect(): Promise<void> {
    if (!window.ethereum) {
      throw new Error('MetaMask not installed');
    }
    this.provider = window.ethereum;
    await this.provider.request({ method: 'eth_requestAccounts' });
  }
  
  async signTransaction(tx: TransactionRequest): Promise<string> {
    return await this.provider.request({
      method: 'eth_sendTransaction',
      params: [tx]
    });
  }
}
```

## Transaction Retry Mechanisms

### Implement exponential backoff for failed transactions
```typescript
// ✅ GOOD: Retry mechanism with exponential backoff
class TransactionRetryService {
  async executeWithRetry<T>(
    operation: () => Promise<T>,
    maxRetries: number = 3,
    baseDelay: number = 1000
  ): Promise<T> {
    let lastError: Error;
    
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error;
        
        if (this.isRetryableError(error) && attempt < maxRetries) {
          const delay = baseDelay * Math.pow(2, attempt);
          await this.sleep(delay);
          continue;
        }
        
        throw error;
      }
    }
    
    throw lastError;
  }
  
  private isRetryableError(error: Error): boolean {
    const retryableErrors = [
      'NETWORK_ERROR',
      'TIMEOUT',
      'RATE_LIMITED',
      'GAS_ESTIMATION_FAILED'
    ];
    return retryableErrors.some(type => error.message.includes(type));
  }
}
```

## Event Emission and Listening

### Standardize blockchain event structure
```typescript
// ✅ GOOD: Standardized event interface
interface BlockchainEvent {
  eventName: string;
  version: string;
  timestamp: string;
  transactionHash: string;
  blockNumber: number;
  chainId: string;
  payload: Record<string, any>;
}

// ✅ GOOD: Event emitter with proper typing
class BlockchainEventEmitter {
  emit(event: BlockchainEvent): void {
    // Validate event structure
    this.validateEvent(event);
    
    // Emit to all listeners
    this.listeners.forEach(listener => {
      try {
        listener(event);
      } catch (error) {
        this.logger.error('Event listener error', { error: error.message });
      }
    });
  }
  
  private validateEvent(event: BlockchainEvent): void {
    const required = ['eventName', 'version', 'timestamp', 'transactionHash'];
    required.forEach(field => {
      if (!event[field]) {
        throw new Error(`Missing required event field: ${field}`);
      }
    });
  }
}
```

## Cross-Chain Compatibility

### Implement chain abstraction layer
```typescript
// ✅ GOOD: Chain abstraction interface
interface IBlockchainProvider {
  chainId: string;
  name: string;
  rpcUrl: string;
  
  getBalance(address: string): Promise<bigint>;
  sendTransaction(tx: TransactionRequest): Promise<string>;
  getTransactionReceipt(txHash: string): Promise<TransactionReceipt>;
}

// ✅ GOOD: Multi-chain provider
class MultiChainProvider {
  private providers: Map<string, IBlockchainProvider> = new Map();
  
  async executeOnChain<T>(
    chainId: string,
    operation: (provider: IBlockchainProvider) => Promise<T>
  ): Promise<T> {
    const provider = this.providers.get(chainId);
    if (!provider) {
      throw new Error(`Unsupported chain: ${chainId}`);
    }
    
    return await operation(provider);
  }
}
```

## Error Handling Standards

### Implement blockchain-specific error types
```typescript
// ✅ GOOD: Blockchain error hierarchy
abstract class BlockchainError extends Error {
  abstract readonly code: string;
  abstract readonly retryable: boolean;
}

class InsufficientFundsError extends BlockchainError {
  readonly code = 'INSUFFICIENT_FUNDS';
  readonly retryable = false;
  
  constructor(required: bigint, available: bigint) {
    super(`Insufficient funds: required ${required}, available ${available}`);
  }
}

class GasEstimationError extends BlockchainError {
  readonly code = 'GAS_ESTIMATION_FAILED';
  readonly retryable = true;
  
  constructor(reason: string) {
    super(`Gas estimation failed: ${reason}`);
  }
}
```

## Best Practices Summary

1. **Always validate inputs** before blockchain operations
2. **Implement proper error handling** with retry mechanisms
3. **Use gas estimation** instead of hardcoded limits
4. **Log operations** without exposing sensitive data
5. **Implement circuit breakers** for network issues
6. **Use type-safe interfaces** for all blockchain interactions
7. **Implement proper wallet abstraction** for different providers
8. **Standardize event structures** for consistency
9. **Use dependency injection** for blockchain providers
10. **Implement comprehensive testing** with blockchain mocks
