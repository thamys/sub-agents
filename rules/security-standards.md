---
description: Security standards for blockchain applications, input validation, and secure coding practices
globs: ["**/*.ts", "**/*.js", "**/*.sol"]
alwaysApply: true
---

# Security Standards for Blockchain Applications

## Input Validation and Sanitization

### Always validate blockchain addresses
```typescript
// ✅ GOOD: Comprehensive address validation
import { isAddress, getAddress } from 'ethers';

export class AddressValidator {
  static validate(address: string): string {
    if (!address) {
      throw new ValidationError('Address is required');
    }
    
    if (!isAddress(address)) {
      throw new ValidationError(`Invalid address format: ${address}`);
    }
    
    // Return checksummed address
    return getAddress(address);
  }
  
  static validateMultiple(addresses: string[]): string[] {
    return addresses.map(addr => this.validate(addr));
  }
}

// ✅ GOOD: Use in services
@Injectable()
export class BlockchainService {
  async transfer(params: TransferParams): Promise<TransferResult> {
    // Validate addresses
    const fromAddress = AddressValidator.validate(params.from);
    const toAddress = AddressValidator.validate(params.to);
    
    // Continue with validated addresses...
  }
}
```

### Implement parameter validation with decorators
```typescript
// ✅ GOOD: Custom validation decorators
export function IsValidAddress() {
  return function (target: any, propertyKey: string) {
    const originalValue = target[propertyKey];
    
    Object.defineProperty(target, propertyKey, {
      get: () => originalValue,
      set: (value: string) => {
        if (!isAddress(value)) {
          throw new ValidationError(`Invalid address: ${value}`);
        }
        target[`_${propertyKey}`] = value;
      }
    });
  };
}

// ✅ GOOD: Use validation decorators
export class TransferParamsDto {
  @IsValidAddress()
  from: string;
  
  @IsValidAddress()
  to: string;
  
  @IsNumber()
  @Min(0)
  amount: number;
}
```

### Sanitize user inputs to prevent injection attacks
```typescript
// ✅ GOOD: Input sanitization
export class InputSanitizer {
  static sanitizeString(input: string): string {
    if (typeof input !== 'string') {
      throw new ValidationError('Input must be a string');
    }
    
    // Remove potentially dangerous characters
    return input
      .replace(/[<>\"'&]/g, '') // Remove HTML/XML characters
      .replace(/[;|&$`]/g, '')  // Remove shell injection characters
      .trim()
      .substring(0, 1000);     // Limit length
  }
  
  static sanitizeObject(obj: Record<string, any>): Record<string, any> {
    const sanitized: Record<string, any> = {};
    
    for (const [key, value] of Object.entries(obj)) {
      if (typeof value === 'string') {
        sanitized[key] = this.sanitizeString(value);
      } else if (typeof value === 'object' && value !== null) {
        sanitized[key] = this.sanitizeObject(value);
      } else {
        sanitized[key] = value;
      }
    }
    
    return sanitized;
  }
}
```

## Secret Management

### Never hardcode private keys or sensitive data
```typescript
// ❌ BAD: Hardcoded private key
const privateKey = '0x1234567890abcdef...'; // NEVER DO THIS

// ✅ GOOD: Use environment variables with validation
export class SecretManager {
  private static validateSecret(secret: string, name: string): string {
    if (!secret) {
      throw new Error(`Missing required secret: ${name}`);
    }
    
    if (secret.length < 32) {
      throw new Error(`Secret ${name} is too short`);
    }
    
    return secret;
  }
  
  static getPrivateKey(): string {
    const key = process.env.BLOCKCHAIN_PRIVATE_KEY;
    return this.validateSecret(key, 'BLOCKCHAIN_PRIVATE_KEY');
  }
  
  static getApiKey(): string {
    const key = process.env.BLOCKCHAIN_API_KEY;
    return this.validateSecret(key, 'BLOCKCHAIN_API_KEY');
  }
}

// ✅ GOOD: Use secure key storage
import { KeyManager } from '@aws-sdk/client-kms';

export class SecureKeyManager {
  constructor(private keyManager: KeyManager) {}
  
  async getPrivateKey(keyId: string): Promise<string> {
    try {
      const result = await this.keyManager.decrypt({
        CiphertextBlob: Buffer.from(keyId, 'base64'),
      });
      
      return result.Plaintext?.toString() || '';
    } catch (error) {
      throw new Error(`Failed to decrypt key: ${error.message}`);
    }
  }
}
```

### Implement secure configuration management
```typescript
// ✅ GOOD: Secure configuration with encryption
export class SecureConfigService {
  private encryptedSecrets: Map<string, string> = new Map();
  
  constructor(private encryptionKey: string) {}
  
  setSecret(key: string, value: string): void {
    const encrypted = this.encrypt(value);
    this.encryptedSecrets.set(key, encrypted);
  }
  
  getSecret(key: string): string {
    const encrypted = this.encryptedSecrets.get(key);
    if (!encrypted) {
      throw new Error(`Secret not found: ${key}`);
    }
    
    return this.decrypt(encrypted);
  }
  
  private encrypt(value: string): string {
    // Use proper encryption library
    return CryptoJS.AES.encrypt(value, this.encryptionKey).toString();
  }
  
  private decrypt(encrypted: string): string {
    const bytes = CryptoJS.AES.decrypt(encrypted, this.encryptionKey);
    return bytes.toString(CryptoJS.enc.Utf8);
  }
}
```

## Transaction Signing Security

### Implement secure signing mechanisms
```typescript
// ✅ GOOD: Secure transaction signing
export class SecureTransactionSigner {
  constructor(
    private wallet: Wallet,
    private logger: Logger,
  ) {}
  
  async signTransaction(transaction: TransactionRequest): Promise<string> {
    try {
      // Validate transaction before signing
      this.validateTransaction(transaction);
      
      // Check wallet balance
      await this.checkBalance(transaction);
      
      // Sign transaction
      const signedTx = await this.wallet.signTransaction(transaction);
      
      // Log signing event (without sensitive data)
      this.logger.info('Transaction signed', {
        to: transaction.to,
        value: transaction.value?.toString(),
        gasLimit: transaction.gasLimit?.toString(),
        nonce: transaction.nonce,
      });
      
      return signedTx;
    } catch (error) {
      this.logger.error('Transaction signing failed', {
        error: error.message,
        to: transaction.to,
      });
      throw new SigningError(`Signing failed: ${error.message}`);
    }
  }
  
  private validateTransaction(tx: TransactionRequest): void {
    if (!tx.to) {
      throw new ValidationError('Transaction recipient is required');
    }
    
    if (!AddressValidator.validate(tx.to)) {
      throw new ValidationError('Invalid recipient address');
    }
    
    if (tx.value && tx.value < 0) {
      throw new ValidationError('Transaction value cannot be negative');
    }
  }
  
  private async checkBalance(tx: TransactionRequest): Promise<void> {
    const balance = await this.wallet.getBalance();
    const required = tx.value || BigInt(0);
    
    if (balance < required) {
      throw new InsufficientFundsError(required, balance);
    }
  }
}
```

### Implement multi-signature support
```typescript
// ✅ GOOD: Multi-signature transaction handling
export class MultiSigTransactionManager {
  constructor(
    private signers: Wallet[],
    private threshold: number,
  ) {
    if (threshold > signers.length) {
      throw new Error('Threshold cannot exceed number of signers');
    }
  }
  
  async createMultiSigTransaction(
    transaction: TransactionRequest,
    requiredSignatures: number = this.threshold
  ): Promise<MultiSigTransaction> {
    const txHash = this.calculateTransactionHash(transaction);
    
    return {
      transaction,
      txHash,
      requiredSignatures,
      signatures: [],
      status: 'pending',
    };
  }
  
  async addSignature(
    multiSigTx: MultiSigTransaction,
    signature: string,
    signerAddress: string
  ): Promise<MultiSigTransaction> {
    // Validate signer
    if (!this.isValidSigner(signerAddress)) {
      throw new Error('Invalid signer');
    }
    
    // Validate signature
    if (!this.validateSignature(multiSigTx.txHash, signature, signerAddress)) {
      throw new Error('Invalid signature');
    }
    
    // Add signature
    multiSigTx.signatures.push({ signature, signerAddress });
    
    // Check if threshold is met
    if (multiSigTx.signatures.length >= multiSigTx.requiredSignatures) {
      multiSigTx.status = 'ready';
    }
    
    return multiSigTx;
  }
}
```

## Access Control and Authorization

### Implement role-based access control
```typescript
// ✅ GOOD: Role-based access control
export enum UserRole {
  ADMIN = 'admin',
  OPERATOR = 'operator',
  VIEWER = 'viewer',
}

export class AccessControlService {
  private permissions: Map<UserRole, string[]> = new Map([
    [UserRole.ADMIN, ['*']], // All permissions
    [UserRole.OPERATOR, ['mint', 'transfer', 'burn']],
    [UserRole.VIEWER, ['read', 'getBalance']],
  ]);
  
  hasPermission(userRole: UserRole, action: string): boolean {
    const userPermissions = this.permissions.get(userRole) || [];
    
    return userPermissions.includes('*') || userPermissions.includes(action);
  }
  
  validateAccess(userRole: UserRole, action: string): void {
    if (!this.hasPermission(userRole, action)) {
      throw new AccessDeniedError(`User role ${userRole} cannot perform ${action}`);
    }
  }
}

// ✅ GOOD: Use in controllers
@Controller('blockchain')
export class BlockchainController {
  constructor(
    private blockchainService: BlockchainService,
    private accessControl: AccessControlService,
  ) {}
  
  @Post('mint')
  @UseGuards(AuthGuard, RoleGuard)
  @Roles(UserRole.ADMIN, UserRole.OPERATOR)
  async mint(
    @Body() params: MintParamsDto,
    @Request() req: any
  ): Promise<MintResultDto> {
    this.accessControl.validateAccess(req.user.role, 'mint');
    return this.blockchainService.mint(params);
  }
}
```

### Implement rate limiting
```typescript
// ✅ GOOD: Rate limiting implementation
export class RateLimiter {
  private requests: Map<string, number[]> = new Map();
  
  constructor(
    private maxRequests: number = 100,
    private windowMs: number = 60000, // 1 minute
  ) {}
  
  async checkLimit(identifier: string): Promise<boolean> {
    const now = Date.now();
    const userRequests = this.requests.get(identifier) || [];
    
    // Remove old requests
    const validRequests = userRequests.filter(
      timestamp => now - timestamp < this.windowMs
    );
    
    if (validRequests.length >= this.maxRequests) {
      return false; // Rate limit exceeded
    }
    
    // Add current request
    validRequests.push(now);
    this.requests.set(identifier, validRequests);
    
    return true;
  }
}

// ✅ GOOD: Use in middleware
@Injectable()
export class RateLimitMiddleware implements NestMiddleware {
  constructor(private rateLimiter: RateLimiter) {}
  
  use(req: Request, res: Response, next: NextFunction) {
    const identifier = req.ip || req.headers['x-forwarded-for'] as string;
    
    if (!this.rateLimiter.checkLimit(identifier)) {
      throw new HttpException(
        'Rate limit exceeded',
        HttpStatus.TOO_MANY_REQUESTS
      );
    }
    
    next();
  }
}
```

## Audit Logging and Compliance

### Implement comprehensive audit logging
```typescript
// ✅ GOOD: Audit logging service
export class AuditLogger {
  constructor(
    private logger: Logger,
    private encryptionService: EncryptionService,
  ) {}
  
  logOperation(
    operation: string,
    userId: string,
    params: Record<string, any>,
    result: 'success' | 'failure',
    error?: Error
  ): void {
    const auditEntry = {
      timestamp: new Date().toISOString(),
      operation,
      userId,
      params: this.sanitizeParams(params),
      result,
      error: error ? error.message : undefined,
      ip: this.getClientIP(),
      userAgent: this.getUserAgent(),
    };
    
    // Encrypt sensitive data
    const encryptedEntry = this.encryptionService.encrypt(auditEntry);
    
    this.logger.log('AUDIT', encryptedEntry);
  }
  
  private sanitizeParams(params: Record<string, any>): Record<string, any> {
    const sanitized = { ...params };
    
    // Remove sensitive fields
    delete sanitized.privateKey;
    delete sanitized.password;
    delete sanitized.secret;
    
    return sanitized;
  }
}

// ✅ GOOD: Use in services
@Injectable()
export class BlockchainService {
  constructor(
    private auditLogger: AuditLogger,
    private logger: Logger,
  ) {}
  
  async mint(params: MintParams, userId: string): Promise<MintResult> {
    try {
      this.auditLogger.logOperation('mint', userId, params, 'success');
      
      const result = await this.executeMint(params);
      
      this.auditLogger.logOperation('mint_completed', userId, { txHash: result.txHash }, 'success');
      
      return result;
    } catch (error) {
      this.auditLogger.logOperation('mint', userId, params, 'failure', error);
      throw error;
    }
  }
}
```

## Security Best Practices Summary

1. **Always validate inputs** before processing
2. **Never hardcode secrets** - use environment variables or secure storage
3. **Implement proper error handling** without exposing sensitive information
4. **Use HTTPS** for all communications
5. **Implement rate limiting** to prevent abuse
6. **Log all operations** for audit purposes
7. **Use proper authentication** and authorization
8. **Encrypt sensitive data** at rest and in transit
9. **Implement input sanitization** to prevent injection attacks
10. **Use secure random number generation** for cryptographic operations
11. **Implement proper session management** with secure cookies
12. **Use Content Security Policy** headers
13. **Implement proper CORS** configuration
14. **Use secure headers** (HSTS, X-Frame-Options, etc.)
15. **Regular security audits** and dependency updates
