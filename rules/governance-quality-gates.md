---
description: Governance standards, quality gates, and project management practices for enterprise blockchain development
globs: ["**/*.md", "**/*.json", "**/*.yml", "**/*.yaml"]
alwaysApply: true
---

# Governance and Quality Gates Standards

## RFC Process Implementation

### Implement Request for Comments (RFC) workflow
```markdown
<!-- ✅ GOOD: RFC Template -->
# RFC: [Title]

## Summary
Brief description of the proposed change.

## Motivation
Why is this change needed? What problem does it solve?

## Detailed Design
Detailed explanation of the proposed solution.

## Alternatives Considered
What other approaches were considered and why were they rejected?

## Implementation Plan
Step-by-step implementation plan with timelines.

## Breaking Changes
List any breaking changes and migration strategies.

## Security Considerations
Security implications and mitigation strategies.

## Performance Impact
Expected performance impact and optimization strategies.

## Testing Strategy
How will this change be tested?

## Documentation Updates
What documentation needs to be updated?

## Reviewers
@username1 @username2

## Status
- [ ] Draft
- [ ] Under Review
- [ ] Approved
- [ ] Implemented
- [ ] Rejected
```

### Implement RFC approval workflow
```typescript
// ✅ GOOD: RFC management service
export interface RFC {
  id: string;
  title: string;
  status: 'draft' | 'under_review' | 'approved' | 'implemented' | 'rejected';
  author: string;
  reviewers: string[];
  createdAt: Date;
  updatedAt: Date;
  content: string;
  comments: RFCComment[];
}

export class RFCService {
  async createRFC(rfc: Omit<RFC, 'id' | 'createdAt' | 'updatedAt'>): Promise<RFC> {
    const newRFC: RFC = {
      ...rfc,
      id: this.generateRFCId(),
      createdAt: new Date(),
      updatedAt: new Date(),
    };
    
    // Validate RFC content
    this.validateRFC(newRFC);
    
    // Store RFC
    await this.storeRFC(newRFC);
    
    // Notify reviewers
    await this.notifyReviewers(newRFC);
    
    return newRFC;
  }
  
  async approveRFC(rfcId: string, approver: string): Promise<void> {
    const rfc = await this.getRFC(rfcId);
    
    if (!rfc.reviewers.includes(approver)) {
      throw new Error('User is not authorized to approve this RFC');
    }
    
    rfc.status = 'approved';
    rfc.updatedAt = new Date();
    
    await this.updateRFC(rfc);
    
    // Notify team of approval
    await this.notifyTeam(rfc);
  }
  
  private validateRFC(rfc: RFC): void {
    if (!rfc.title || rfc.title.length < 10) {
      throw new Error('RFC title must be at least 10 characters');
    }
    
    if (!rfc.content || rfc.content.length < 100) {
      throw new Error('RFC content must be at least 100 characters');
    }
    
    if (rfc.reviewers.length < 2) {
      throw new Error('RFC must have at least 2 reviewers');
    }
  }
}
```

## CODEOWNERS Configuration

### Implement comprehensive CODEOWNERS file
```markdown
# ✅ GOOD: CODEOWNERS file structure
# Global owners
* @team-lead @senior-developer

# Core blockchain module
/src/blockchain/ @blockchain-team @senior-developer
/src/services/blockchain.service.ts @blockchain-team @security-expert
/src/interfaces/ @blockchain-team @architect

# Security-critical files
/src/security/ @security-expert @senior-developer
/src/auth/ @security-expert @senior-developer
**/private-key* @security-expert
**/secret* @security-expert

# Configuration files
/.cursorrules @team-lead @senior-developer
/package.json @team-lead @devops
/tsconfig.json @senior-developer @architect

# Documentation
/docs/ @technical-writer @senior-developer
/README.md @technical-writer @team-lead

# Tests
/**/*.spec.ts @senior-developer @qa-lead
/**/*.test.ts @senior-developer @qa-lead

# CI/CD
/.github/ @devops @team-lead
/docker/ @devops @senior-developer

# Database
/migrations/ @database-admin @senior-developer
/schema/ @database-admin @senior-developer
```

### Implement automated CODEOWNERS validation
```typescript
// ✅ GOOD: CODEOWNERS validation service
export class CodeOwnersValidator {
  async validatePullRequest(pr: PullRequest): Promise<ValidationResult> {
    const changedFiles = await this.getChangedFiles(pr);
    const requiredReviewers = await this.getRequiredReviewers(changedFiles);
    const currentReviewers = pr.reviewers;
    
    const missingReviewers = requiredReviewers.filter(
      reviewer => !currentReviewers.includes(reviewer)
    );
    
    if (missingReviewers.length > 0) {
      return {
        valid: false,
        message: `Missing required reviewers: ${missingReviewers.join(', ')}`,
        missingReviewers,
      };
    }
    
    return { valid: true };
  }
  
  private async getRequiredReviewers(files: string[]): Promise<string[]> {
    const codeOwners = await this.parseCodeOwners();
    const requiredReviewers = new Set<string>();
    
    for (const file of files) {
      const owners = this.getOwnersForFile(file, codeOwners);
      owners.forEach(owner => requiredReviewers.add(owner));
    }
    
    return Array.from(requiredReviewers);
  }
}
```

## Automated Quality Gates

### Implement comprehensive linting rules
```json
// ✅ GOOD: ESLint configuration
{
  "extends": [
    "@typescript-eslint/recommended",
    "@typescript-eslint/recommended-requiring-type-checking",
    "plugin:security/recommended",
    "plugin:import/recommended",
    "plugin:import/typescript"
  ],
  "rules": {
    // Security rules
    "security/detect-object-injection": "error",
    "security/detect-non-literal-regexp": "error",
    "security/detect-unsafe-regex": "error",
    
    // TypeScript rules
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/explicit-function-return-type": "error",
    "@typescript-eslint/no-non-null-assertion": "error",
    
    // Import rules
    "import/order": ["error", {
      "groups": ["builtin", "external", "internal", "parent", "sibling", "index"],
      "newlines-between": "always"
    }],
    
    // General rules
    "no-console": "warn",
    "no-debugger": "error",
    "prefer-const": "error",
    "no-var": "error"
  }
}
```

### Implement automated security scanning
```yaml
# ✅ GOOD: GitHub Actions security workflow
name: Security Scan

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
      
      - name: Run npm audit
        run: npm audit --audit-level=moderate
      
      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

### Implement automated testing gates
```yaml
# ✅ GOOD: Testing workflow
name: Quality Gates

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
      
      - name: Run unit tests
        run: npm run test:unit
      
      - name: Run integration tests
        run: npm run test:integration
      
      - name: Run contract tests
        run: npm run test:contract
      
      - name: Generate coverage report
        run: npm run test:coverage
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage/lcov.info
          flags: unittests
          name: codecov-umbrella
      
      - name: Check coverage threshold
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80% threshold"
            exit 1
          fi
```

## Documentation Standards

### Implement comprehensive API documentation
```typescript
// ✅ GOOD: OpenAPI/Swagger documentation
@ApiTags('Blockchain Operations')
@Controller('blockchain')
export class BlockchainController {
  @Post('mint')
  @ApiOperation({ 
    summary: 'Mint tokens',
    description: 'Creates new tokens and assigns them to a specified address'
  })
  @ApiBody({ 
    type: MintParamsDto,
    description: 'Mint parameters including recipient address and amount'
  })
  @ApiResponse({ 
    status: 200, 
    description: 'Mint operation successful',
    type: MintResultDto
  })
  @ApiResponse({ 
    status: 400, 
    description: 'Invalid parameters provided',
    type: ErrorResponseDto
  })
  @ApiResponse({ 
    status: 500, 
    description: 'Internal server error',
    type: ErrorResponseDto
  })
  async mint(@Body() params: MintParamsDto): Promise<MintResultDto> {
    // Implementation...
  }
}
```

### Implement comprehensive README documentation
```markdown
# ✅ GOOD: Comprehensive README structure

# Blockchain Module

A comprehensive NestJS module for blockchain operations with support for multiple chains, secure transaction handling, and enterprise-grade observability.

## Features

- 🔗 **Multi-chain Support**: Ethereum, Polygon, BSC, and more
- 🔒 **Secure Operations**: Private key management and secure signing
- 📊 **Observability**: OpenTelemetry integration with structured logging
- 🚀 **Performance**: Optimized gas estimation and batch operations
- 🧪 **Testing**: Comprehensive test suite with 80%+ coverage
- 📚 **Documentation**: Complete API documentation and examples

## Installation

```bash
npm install @company/blockchain-module
```

## Quick Start

```typescript
import { BlockchainModule } from '@company/blockchain-module';

@Module({
  imports: [
    BlockchainModule.forRoot({
      chainId: '1',
      rpcUrl: 'https://mainnet.infura.io/v3/YOUR_PROJECT_ID',
    }),
  ],
})
export class AppModule {}
```

## Configuration

### Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `BLOCKCHAIN_CHAIN_ID` | Blockchain network ID | Yes | - |
| `BLOCKCHAIN_RPC_URL` | RPC endpoint URL | Yes | - |
| `BLOCKCHAIN_PRIVATE_KEY` | Private key for signing | Yes | - |
| `BLOCKCHAIN_GAS_PRICE` | Gas price in wei | No | Auto |
| `BLOCKCHAIN_RETRY_ATTEMPTS` | Number of retry attempts | No | 3 |

### Advanced Configuration

```typescript
BlockchainModule.forRoot({
  chainId: '1',
  rpcUrl: 'https://mainnet.infura.io/v3/YOUR_PROJECT_ID',
  gasPolicy: new CustomGasPolicy(),
  retryPolicy: new ExponentialBackoffPolicy(),
  monitoring: {
    enabled: true,
    metricsEndpoint: 'http://localhost:9090/metrics',
  },
})
```

## API Reference

### BlockchainService

#### mint(params: MintParams): Promise<MintResult>

Mints tokens to a specified address.

**Parameters:**
- `params.toAddress` (string): Recipient address
- `params.amount` (number): Amount to mint
- `params.contractAddress` (string): Token contract address

**Returns:**
- `txHash` (string): Transaction hash
- `gasUsed` (bigint): Gas consumed
- `status` (string): Transaction status

**Example:**
```typescript
const result = await blockchainService.mint({
  toAddress: '0x742d35Cc6634C0532925a3b8D4C9db96C4b4d8b6',
  amount: 1000,
  contractAddress: '0x1234567890123456789012345678901234567890'
});
```

## Testing

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run specific test suite
npm run test:unit
npm run test:integration
npm run test:contract
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Follow the coding standards
4. Add tests for new functionality
5. Submit a pull request

## License

MIT License - see LICENSE file for details.
```

## Version Compatibility

### Implement semantic versioning strategy
```typescript
// ✅ GOOD: Version compatibility service
export class VersionCompatibilityService {
  async checkCompatibility(
    currentVersion: string,
    targetVersion: string
  ): Promise<CompatibilityResult> {
    const current = this.parseVersion(currentVersion);
    const target = this.parseVersion(targetVersion);
    
    if (current.major !== target.major) {
      return {
        compatible: false,
        reason: 'Major version mismatch',
        migrationRequired: true,
      };
    }
    
    if (current.minor < target.minor) {
      return {
        compatible: false,
        reason: 'Minor version upgrade required',
        migrationRequired: false,
      };
    }
    
    return {
      compatible: true,
      reason: 'Versions are compatible',
      migrationRequired: false,
    };
  }
  
  private parseVersion(version: string): Version {
    const [major, minor, patch] = version.split('.').map(Number);
    return { major, minor, patch };
  }
}
```

## Governance Best Practices Summary

1. **Implement RFC process** - Document all significant changes
2. **Use CODEOWNERS** - Ensure proper code review coverage
3. **Automated quality gates** - Linting, testing, security scanning
4. **Comprehensive documentation** - API docs, README, examples
5. **Semantic versioning** - Clear versioning strategy
6. **Automated testing** - Unit, integration, and contract tests
7. **Security scanning** - Regular vulnerability assessments
8. **Code coverage** - Maintain high test coverage
9. **Dependency management** - Regular updates and security patches
10. **Performance monitoring** - Track and optimize performance
11. **Change management** - Proper approval workflows
12. **Knowledge sharing** - Regular team reviews and documentation
13. **Continuous improvement** - Regular process reviews
14. **Compliance** - Meet regulatory and security requirements
15. **Transparency** - Clear communication of changes and decisions
