---
description: NestJS module development standards for NPM distribution and enterprise applications
globs: ["**/*.module.ts", "**/*.service.ts", "**/*.controller.ts", "**/*.provider.ts"]
alwaysApply: true
---

# NestJS Module Development Standards

## Module Architecture Rules

### Always use proper dependency injection tokens
```typescript
// ✅ GOOD: Custom injection tokens
export const BLOCKCHAIN_SERVICE_TOKEN = Symbol('BLOCKCHAIN_SERVICE');
export const TRANSACTION_SERVICE_TOKEN = Symbol('TRANSACTION_SERVICE');
export const GAS_POLICY_TOKEN = Symbol('GAS_POLICY');

// ✅ GOOD: Provider registration with tokens
@Module({
  providers: [
    {
      provide: BLOCKCHAIN_SERVICE_TOKEN,
      useClass: BlockchainService,
    },
    {
      provide: GAS_POLICY_TOKEN,
      useValue: new DefaultGasPolicy(),
    },
  ],
  exports: [BLOCKCHAIN_SERVICE_TOKEN, GAS_POLICY_TOKEN],
})
export class BlockchainModule {}
```

### Implement robust configuration validation
```typescript
// ✅ GOOD: Configuration validation with Joi
import * as Joi from 'joi';

export const blockchainConfigSchema = Joi.object({
  chainId: Joi.string().required(),
  rpcUrl: Joi.string().uri().required(),
  gasPrice: Joi.number().min(1).optional(),
  retryAttempts: Joi.number().min(0).max(10).default(3),
  timeout: Joi.number().min(1000).default(30000),
});

// ✅ GOOD: Configuration service with validation
@Injectable()
export class BlockchainConfigService {
  constructor(private configService: ConfigService) {
    this.validateConfig();
  }
  
  private validateConfig(): void {
    const config = this.configService.get('blockchain');
    const { error } = blockchainConfigSchema.validate(config);
    
    if (error) {
      throw new Error(`Invalid blockchain configuration: ${error.message}`);
    }
  }
  
  get chainId(): string {
    return this.configService.get<string>('blockchain.chainId');
  }
}
```

### Design for extensibility with custom providers
```typescript
// ✅ GOOD: Extensible module design
export interface IBlockchainProvider {
  getBalance(address: string): Promise<bigint>;
  sendTransaction(tx: TransactionRequest): Promise<string>;
}

@Module({
  providers: [
    {
      provide: 'BLOCKCHAIN_PROVIDER',
      useFactory: (config: BlockchainConfigService) => {
        // Allow custom provider injection
        return config.customProvider || new DefaultBlockchainProvider(config);
      },
      inject: [BlockchainConfigService],
    },
  ],
})
export class BlockchainModule {
  static forRoot(options: BlockchainModuleOptions): DynamicModule {
    return {
      module: BlockchainModule,
      providers: [
        {
          provide: 'BLOCKCHAIN_OPTIONS',
          useValue: options,
        },
        // Custom provider if specified
        ...(options.customProvider ? [{
          provide: 'BLOCKCHAIN_PROVIDER',
          useClass: options.customProvider,
        }] : []),
      ],
      exports: ['BLOCKCHAIN_PROVIDER'],
    };
  }
}
```

## Service Development Standards

### Implement proper service interfaces
```typescript
// ✅ GOOD: Service interface definition
export interface IBlockchainService {
  mint(params: MintParams): Promise<MintResult>;
  transfer(params: TransferParams): Promise<TransferResult>;
  burn(params: BurnParams): Promise<BurnResult>;
  getTransactionStatus(txHash: string): Promise<TransactionStatus>;
}

// ✅ GOOD: Service implementation with proper error handling
@Injectable()
export class BlockchainService implements IBlockchainService {
  constructor(
    @Inject('BLOCKCHAIN_PROVIDER') private provider: IBlockchainProvider,
    @Inject('GAS_POLICY_TOKEN') private gasPolicy: IGasPolicy,
    private logger: Logger,
  ) {}
  
  async mint(params: MintParams): Promise<MintResult> {
    try {
      // Validate parameters
      this.validateMintParams(params);
      
      // Estimate gas
      const gasEstimate = await this.gasPolicy.calculateGas(params);
      
      // Execute transaction
      const txHash = await this.provider.sendTransaction({
        to: params.contractAddress,
        data: this.encodeMintData(params),
        gasLimit: gasEstimate.gasLimit,
        gasPrice: gasEstimate.gasPrice,
      });
      
      // Log success
      this.logger.log(`Mint transaction sent: ${txHash}`);
      
      return {
        txHash,
        gasUsed: gasEstimate.gasLimit,
        status: 'pending',
      };
    } catch (error) {
      this.logger.error(`Mint failed: ${error.message}`);
      throw new BlockchainError(`Mint operation failed: ${error.message}`);
    }
  }
}
```

### Implement proper controller patterns
```typescript
// ✅ GOOD: Controller with proper validation and error handling
@Controller('blockchain')
@ApiTags('Blockchain Operations')
export class BlockchainController {
  constructor(
    private blockchainService: IBlockchainService,
    private logger: Logger,
  ) {}
  
  @Post('mint')
  @ApiOperation({ summary: 'Mint tokens' })
  @ApiResponse({ status: 200, description: 'Mint successful' })
  @ApiResponse({ status: 400, description: 'Invalid parameters' })
  async mint(@Body() params: MintParamsDto): Promise<MintResultDto> {
    try {
      const result = await this.blockchainService.mint(params);
      return MintResultDto.fromDomain(result);
    } catch (error) {
      this.logger.error(`Mint controller error: ${error.message}`);
      throw new HttpException(
        error.message,
        error instanceof ValidationError ? HttpStatus.BAD_REQUEST : HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
  }
}
```

## Testing Requirements

### Implement comprehensive contract testing
```typescript
// ✅ GOOD: Contract testing for interfaces
describe('IBlockchainService Contract', () => {
  let service: IBlockchainService;
  let mockProvider: jest.Mocked<IBlockchainProvider>;
  
  beforeEach(() => {
    mockProvider = createMockProvider();
    service = new BlockchainService(mockProvider, mockGasPolicy, mockLogger);
  });
  
  it('should implement mint method', async () => {
    const params: MintParams = {
      toAddress: '0x123...',
      amount: 100,
      contractAddress: '0xabc...',
    };
    
    mockProvider.sendTransaction.mockResolvedValue('0xtx123');
    
    const result = await service.mint(params);
    
    expect(result).toHaveProperty('txHash');
    expect(result).toHaveProperty('gasUsed');
    expect(result).toHaveProperty('status');
  });
  
  it('should handle mint errors gracefully', async () => {
    const params: MintParams = {
      toAddress: 'invalid',
      amount: -1,
      contractAddress: '0xabc...',
    };
    
    await expect(service.mint(params)).rejects.toThrow(ValidationError);
  });
});
```

### Create comprehensive mocks for blockchain interactions
```typescript
// ✅ GOOD: Comprehensive blockchain mocks
export class BlockchainMock implements IBlockchainProvider {
  private transactions: Map<string, TransactionReceipt> = new Map();
  private balances: Map<string, bigint> = new Map();
  
  constructor() {
    // Setup default test data
    this.balances.set('0x123...', BigInt('1000000000000000000')); // 1 ETH
  }
  
  async getBalance(address: string): Promise<bigint> {
    return this.balances.get(address) || BigInt(0);
  }
  
  async sendTransaction(tx: TransactionRequest): Promise<string> {
    const txHash = `0x${Math.random().toString(16).substr(2, 64)}`;
    
    // Simulate transaction processing
    setTimeout(() => {
      this.transactions.set(txHash, {
        transactionHash: txHash,
        blockNumber: 12345,
        gasUsed: BigInt(21000),
        status: 1,
      });
    }, 100);
    
    return txHash;
  }
  
  async getTransactionReceipt(txHash: string): Promise<TransactionReceipt> {
    return this.transactions.get(txHash) || null;
  }
}
```

## Package Distribution Standards

### Implement proper TypeScript declarations
```typescript
// ✅ GOOD: Complete type definitions
export interface BlockchainModuleOptions {
  chainId: string;
  rpcUrl: string;
  gasPrice?: number;
  retryAttempts?: number;
  timeout?: number;
  customProvider?: new (...args: any[]) => IBlockchainProvider;
}

export interface MintParams {
  toAddress: string;
  amount: number;
  contractAddress: string;
  metadata?: Record<string, any>;
}

export interface MintResult {
  txHash: string;
  gasUsed: bigint;
  status: 'pending' | 'confirmed' | 'failed';
  blockNumber?: number;
}

// ✅ GOOD: Re-export all public interfaces
export * from './interfaces';
export * from './services';
export * from './providers';
export * from './decorators';
```

### Implement comprehensive JSDoc documentation
```typescript
/**
 * Blockchain service for handling Web3 operations
 * 
 * @example
 * ```typescript
 * const blockchainService = new BlockchainService(provider, gasPolicy, logger);
 * const result = await blockchainService.mint({
 *   toAddress: '0x123...',
 *   amount: 100,
 *   contractAddress: '0xabc...'
 * });
 * ```
 * 
 * @public
 */
@Injectable()
export class BlockchainService {
  /**
   * Mints tokens to a specified address
   * 
   * @param params - Mint parameters including recipient address and amount
   * @returns Promise resolving to mint transaction result
   * @throws {ValidationError} When parameters are invalid
   * @throws {BlockchainError} When blockchain operation fails
   * 
   * @example
   * ```typescript
   * const result = await service.mint({
   *   toAddress: '0x742d35Cc6634C0532925a3b8D4C9db96C4b4d8b6',
   *   amount: 1000,
   *   contractAddress: '0x1234567890123456789012345678901234567890'
   * });
   * console.log(`Transaction hash: ${result.txHash}`);
   * ```
   */
  async mint(params: MintParams): Promise<MintResult> {
    // Implementation...
  }
}
```

## CI/CD Pipeline Standards

### Implement automated testing and building
```yaml
# ✅ GOOD: GitHub Actions workflow
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration
      - run: npm run test:contract
      - run: npm run test:coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage/lcov.info

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - run: npm ci
      - run: npm run build
      - run: npm run test:build
      
      - name: Publish to NPM
        if: github.ref == 'refs/heads/main'
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

## Best Practices Summary

1. **Always use injection tokens** for better testability and flexibility
2. **Implement configuration validation** with proper error messages
3. **Design for extensibility** with custom providers and options
4. **Use proper interfaces** for all service contracts
5. **Implement comprehensive testing** with mocks and contract tests
6. **Document all public APIs** with JSDoc and examples
7. **Use proper error handling** with custom error types
8. **Implement logging** for all operations without sensitive data
9. **Use dependency injection** for all dependencies
10. **Implement CI/CD pipelines** with automated testing and publishing
