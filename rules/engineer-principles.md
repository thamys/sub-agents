---
description: Engineering principles with detailed examples and enforcement guidelines
globs: ["**/*.ts", "**/*.js", "**/*.sol"]
alwaysApply: true
---

# Engineering Principles

## SOLID Principles

### S - Single Responsibility Principle (SRP)
**Definition**: A class should have only one reason to change.

```typescript
// ❌ BAD: Multiple responsibilities
class UserService {
  async createUser(userData: UserData): Promise<User> {
    // User creation logic
    const user = await this.userRepository.create(userData);
    
    // Email sending logic (different responsibility)
    await this.emailService.sendWelcomeEmail(user.email);
    
    // Logging logic (different responsibility)
    this.logger.log(`User created: ${user.id}`);
    
    return user;
  }
}

// ✅ GOOD: Single responsibility
class UserService {
  constructor(private userRepository: UserRepository) {}
  
  async createUser(userData: UserData): Promise<User> {
    return await this.userRepository.create(userData);
  }
}

class EmailService {
  constructor(private emailProvider: EmailProvider) {}
  
  async sendWelcomeEmail(email: string): Promise<void> {
    await this.emailProvider.send({
      to: email,
      subject: 'Welcome!',
      template: 'welcome'
    });
  }
}

class UserLogger {
  constructor(private logger: Logger) {}
  
  logUserCreation(userId: string): void {
    this.logger.log(`User created: ${userId}`);
  }
}
```

### O - Open/Closed Principle (OCP)
**Definition**: Software entities should be open for extension but closed for modification.

```typescript
// ❌ BAD: Closed for extension, requires modification
class PaymentProcessor {
  processPayment(payment: Payment): void {
    if (payment.type === 'credit_card') {
      this.processCreditCard(payment);
    } else if (payment.type === 'paypal') {
      this.processPayPal(payment);
    } else if (payment.type === 'crypto') {
      this.processCrypto(payment);
    }
    // Adding new payment type requires modifying this class
  }
}

// ✅ GOOD: Open for extension, closed for modification
interface PaymentStrategy {
  process(payment: Payment): Promise<PaymentResult>;
}

class CreditCardStrategy implements PaymentStrategy {
  async process(payment: Payment): Promise<PaymentResult> {
    // Credit card processing logic
    return { success: true, transactionId: 'cc_123' };
  }
}

class PayPalStrategy implements PaymentStrategy {
  async process(payment: Payment): Promise<PaymentResult> {
    // PayPal processing logic
    return { success: true, transactionId: 'pp_456' };
  }
}

class CryptoStrategy implements PaymentStrategy {
  async process(payment: Payment): Promise<PaymentResult> {
    // Crypto processing logic
    return { success: true, transactionId: 'crypto_789' };
  }
}

class PaymentProcessor {
  constructor(private strategies: Map<string, PaymentStrategy>) {}
  
  async processPayment(payment: Payment): Promise<PaymentResult> {
    const strategy = this.strategies.get(payment.type);
    if (!strategy) {
      throw new Error(`Unsupported payment type: ${payment.type}`);
    }
    return await strategy.process(payment);
  }
  
  // Adding new payment type doesn't require modifying this class
  addStrategy(type: string, strategy: PaymentStrategy): void {
    this.strategies.set(type, strategy);
  }
}
```

### L - Liskov Substitution Principle (LSP)
**Definition**: Objects of a superclass should be replaceable with objects of a subclass without breaking functionality.

```typescript
// ❌ BAD: Violates LSP
class Bird {
  fly(): void {
    console.log('Flying...');
  }
}

class Penguin extends Bird {
  fly(): void {
    throw new Error('Penguins cannot fly!');
  }
}

// This breaks the principle - Penguin cannot substitute Bird
function makeBirdFly(bird: Bird): void {
  bird.fly(); // This will throw error for Penguin
}

// ✅ GOOD: Follows LSP
interface Flyable {
  fly(): void;
}

interface Swimmable {
  swim(): void;
}

class Eagle implements Flyable {
  fly(): void {
    console.log('Eagle is flying high!');
  }
}

class Penguin implements Swimmable {
  swim(): void {
    console.log('Penguin is swimming!');
  }
}

class Duck implements Flyable, Swimmable {
  fly(): void {
    console.log('Duck is flying low!');
  }
  
  swim(): void {
    console.log('Duck is swimming!');
  }
}

// Now we can safely substitute implementations
function makeAnimalFly(animal: Flyable): void {
  animal.fly(); // Works for any Flyable animal
}
```

### I - Interface Segregation Principle (ISP)
**Definition**: Clients should not be forced to depend on interfaces they don't use.

```typescript
// ❌ BAD: Fat interface forcing unnecessary dependencies
interface Worker {
  work(): void;
  eat(): void;
  sleep(): void;
  code(): void;
  design(): void;
  test(): void;
}

class Developer implements Worker {
  work(): void { /* work logic */ }
  eat(): void { /* eat logic */ }
  sleep(): void { /* sleep logic */ }
  code(): void { /* coding logic */ }
  design(): void { /* forced to implement but doesn't design */ }
  test(): void { /* forced to implement but doesn't test */ }
}

// ✅ GOOD: Segregated interfaces
interface Workable {
  work(): void;
}

interface Eatable {
  eat(): void;
}

interface Sleepable {
  sleep(): void;
}

interface Codable {
  code(): void;
}

interface Designable {
  design(): void;
}

interface Testable {
  test(): void;
}

class Developer implements Workable, Eatable, Sleepable, Codable {
  work(): void { /* work logic */ }
  eat(): void { /* eat logic */ }
  sleep(): void { /* sleep logic */ }
  code(): void { /* coding logic */ }
}

class Designer implements Workable, Eatable, Sleepable, Designable {
  work(): void { /* work logic */ }
  eat(): void { /* eat logic */ }
  sleep(): void { /* sleep logic */ }
  design(): void { /* design logic */ }
}

class Tester implements Workable, Eatable, Sleepable, Testable {
  work(): void { /* work logic */ }
  eat(): void { /* eat logic */ }
  sleep(): void { /* sleep logic */ }
  test(): void { /* test logic */ }
}
```

### D - Dependency Inversion Principle (DIP)
**Definition**: High-level modules should not depend on low-level modules. Both should depend on abstractions.

```typescript
// ❌ BAD: High-level module depends on low-level module
class EmailService {
  constructor(private smtpClient: SMTPClient) {}
  
  async sendEmail(to: string, subject: string, body: string): Promise<void> {
    await this.smtpClient.send({
      to,
      subject,
      body,
      from: 'noreply@company.com'
    });
  }
}

class NotificationService {
  constructor(private emailService: EmailService) {}
  
  async sendWelcomeNotification(user: User): Promise<void> {
    await this.emailService.sendEmail(
      user.email,
      'Welcome!',
      'Welcome to our platform!'
    );
  }
}

// ✅ GOOD: Both depend on abstractions
interface EmailProvider {
  sendEmail(to: string, subject: string, body: string): Promise<void>;
}

interface NotificationProvider {
  sendNotification(user: User, message: string): Promise<void>;
}

class SMTPEmailProvider implements EmailProvider {
  constructor(private smtpClient: SMTPClient) {}
  
  async sendEmail(to: string, subject: string, body: string): Promise<void> {
    await this.smtpClient.send({ to, subject, body });
  }
}

class SESEmailProvider implements EmailProvider {
  constructor(private sesClient: SESClient) {}
  
  async sendEmail(to: string, subject: string, body: string): Promise<void> {
    await this.sesClient.send({ to, subject, body });
  }
}

class EmailNotificationProvider implements NotificationProvider {
  constructor(private emailProvider: EmailProvider) {}
  
  async sendNotification(user: User, message: string): Promise<void> {
    await this.emailProvider.sendEmail(
      user.email,
      'Notification',
      message
    );
  }
}

class NotificationService {
  constructor(private notificationProvider: NotificationProvider) {}
  
  async sendWelcomeNotification(user: User): Promise<void> {
    await this.notificationProvider.sendNotification(
      user,
      'Welcome to our platform!'
    );
  }
}
```

## KISS Principle (Keep It Simple, Stupid)

**Definition**: Simplicity should be a key goal and unnecessary complexity should be avoided.

```typescript
// ❌ BAD: Overly complex solution
class ComplexUserValidator {
  private emailRegex = /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$/;
  private phoneRegex = /^\+?[\d\s\-\(\)]{10,}$/;
  private passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
  
  validateUser(user: User): ValidationResult {
    const errors: string[] = [];
    
    if (!this.isValidEmail(user.email)) {
      errors.push('Invalid email format');
    }
    
    if (!this.isValidPhone(user.phone)) {
      errors.push('Invalid phone format');
    }
    
    if (!this.isValidPassword(user.password)) {
      errors.push('Password must contain at least 8 characters with uppercase, lowercase, number and special character');
    }
    
    if (user.age < 18 || user.age > 120) {
      errors.push('Age must be between 18 and 120');
    }
    
    return {
      isValid: errors.length === 0,
      errors
    };
  }
  
  private isValidEmail(email: string): boolean {
    return this.emailRegex.test(email);
  }
  
  private isValidPhone(phone: string): boolean {
    return this.phoneRegex.test(phone);
  }
  
  private isValidPassword(password: string): boolean {
    return this.passwordRegex.test(password);
  }
}

// ✅ GOOD: Simple and clear solution
class SimpleUserValidator {
  validateUser(user: User): ValidationResult {
    const errors: string[] = [];
    
    if (!user.email?.includes('@')) {
      errors.push('Invalid email');
    }
    
    if (!user.phone || user.phone.length < 10) {
      errors.push('Invalid phone');
    }
    
    if (!user.password || user.password.length < 8) {
      errors.push('Password too short');
    }
    
    if (user.age < 18) {
      errors.push('Must be 18 or older');
    }
    
    return {
      isValid: errors.length === 0,
      errors
    };
  }
}

// ❌ BAD: Complex blockchain transaction builder
class ComplexTransactionBuilder {
  private transaction: any = {};
  
  setFrom(address: string): this {
    this.transaction.from = address;
    return this;
  }
  
  setTo(address: string): this {
    this.transaction.to = address;
    return this;
  }
  
  setValue(value: string): this {
    this.transaction.value = value;
    return this;
  }
  
  setGasLimit(gasLimit: string): this {
    this.transaction.gasLimit = gasLimit;
    return this;
  }
  
  setGasPrice(gasPrice: string): this {
    this.transaction.gasPrice = gasPrice;
    return this;
  }
  
  setNonce(nonce: number): this {
    this.transaction.nonce = nonce;
    return this;
  }
  
  setData(data: string): this {
    this.transaction.data = data;
    return this;
  }
  
  build(): Transaction {
    return this.transaction;
  }
}

// ✅ GOOD: Simple transaction creation
class SimpleTransactionBuilder {
  createTransaction(params: TransactionParams): Transaction {
    return {
      from: params.from,
      to: params.to,
      value: params.value,
      gasLimit: params.gasLimit || '21000',
      gasPrice: params.gasPrice || '20000000000', // 20 gwei
      nonce: params.nonce,
      data: params.data || '0x'
    };
  }
}
```

## DRY Principle (Don't Repeat Yourself)

**Definition**: Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

```typescript
// ❌ BAD: Repeated validation logic
class UserService {
  async createUser(userData: UserData): Promise<User> {
    if (!userData.email || !userData.email.includes('@')) {
      throw new Error('Invalid email');
    }
    if (!userData.password || userData.password.length < 8) {
      throw new Error('Password too short');
    }
    if (userData.age < 18) {
      throw new Error('Must be 18 or older');
    }
    
    return await this.userRepository.create(userData);
  }
  
  async updateUser(id: string, userData: Partial<UserData>): Promise<User> {
    if (userData.email && !userData.email.includes('@')) {
      throw new Error('Invalid email');
    }
    if (userData.password && userData.password.length < 8) {
      throw new Error('Password too short');
    }
    if (userData.age && userData.age < 18) {
      throw new Error('Must be 18 or older');
    }
    
    return await this.userRepository.update(id, userData);
  }
}

// ✅ GOOD: Extracted validation logic
class UserValidator {
  validateEmail(email: string): void {
    if (!email || !email.includes('@')) {
      throw new Error('Invalid email');
    }
  }
  
  validatePassword(password: string): void {
    if (!password || password.length < 8) {
      throw new Error('Password too short');
    }
  }
  
  validateAge(age: number): void {
    if (age < 18) {
      throw new Error('Must be 18 or older');
    }
  }
  
  validateUserData(userData: UserData): void {
    this.validateEmail(userData.email);
    this.validatePassword(userData.password);
    this.validateAge(userData.age);
  }
  
  validatePartialUserData(userData: Partial<UserData>): void {
    if (userData.email) this.validateEmail(userData.email);
    if (userData.password) this.validatePassword(userData.password);
    if (userData.age) this.validateAge(userData.age);
  }
}

class UserService {
  constructor(
    private userRepository: UserRepository,
    private validator: UserValidator
  ) {}
  
  async createUser(userData: UserData): Promise<User> {
    this.validator.validateUserData(userData);
    return await this.userRepository.create(userData);
  }
  
  async updateUser(id: string, userData: Partial<UserData>): Promise<User> {
    this.validator.validatePartialUserData(userData);
    return await this.userRepository.update(id, userData);
  }
}

// ❌ BAD: Repeated blockchain operation logic
class BlockchainService {
  async mintToken(to: string, amount: number): Promise<string> {
    const gasEstimate = await this.estimateGas('mint', [to, amount]);
    const gasPrice = await this.getGasPrice();
    const nonce = await this.getNonce();
    
    const tx = {
      to: this.contractAddress,
      data: this.encodeMintData(to, amount),
      gasLimit: gasEstimate,
      gasPrice: gasPrice,
      nonce: nonce
    };
    
    const signedTx = await this.signTransaction(tx);
    return await this.sendTransaction(signedTx);
  }
  
  async transferToken(from: string, to: string, amount: number): Promise<string> {
    const gasEstimate = await this.estimateGas('transfer', [from, to, amount]);
    const gasPrice = await this.getGasPrice();
    const nonce = await this.getNonce();
    
    const tx = {
      to: this.contractAddress,
      data: this.encodeTransferData(from, to, amount),
      gasLimit: gasEstimate,
      gasPrice: gasPrice,
      nonce: nonce
    };
    
    const signedTx = await this.signTransaction(tx);
    return await this.sendTransaction(signedTx);
  }
}

// ✅ GOOD: Extracted common transaction logic
class TransactionBuilder {
  async buildTransaction(
    contractAddress: string,
    method: string,
    params: any[],
    from: string
  ): Promise<Transaction> {
    const gasEstimate = await this.estimateGas(method, params);
    const gasPrice = await this.getGasPrice();
    const nonce = await this.getNonce(from);
    
    return {
      to: contractAddress,
      data: this.encodeMethodData(method, params),
      gasLimit: gasEstimate,
      gasPrice: gasPrice,
      nonce: nonce
    };
  }
  
  async executeTransaction(tx: Transaction): Promise<string> {
    const signedTx = await this.signTransaction(tx);
    return await this.sendTransaction(signedTx);
  }
}

class BlockchainService {
  constructor(private transactionBuilder: TransactionBuilder) {}
  
  async mintToken(to: string, amount: number): Promise<string> {
    const tx = await this.transactionBuilder.buildTransaction(
      this.contractAddress,
      'mint',
      [to, amount],
      this.walletAddress
    );
    
    return await this.transactionBuilder.executeTransaction(tx);
  }
  
  async transferToken(from: string, to: string, amount: number): Promise<string> {
    const tx = await this.transactionBuilder.buildTransaction(
      this.contractAddress,
      'transfer',
      [from, to, amount],
      from
    );
    
    return await this.transactionBuilder.executeTransaction(tx);
  }
}
```

## Enforcement Guidelines

### Code Review Checklist
- [ ] **SRP**: Does each class have a single, well-defined responsibility?
- [ ] **OCP**: Can new functionality be added without modifying existing code?
- [ ] **LSP**: Can subclasses be substituted for their base classes without breaking functionality?
- [ ] **ISP**: Are interfaces focused and not forcing unnecessary dependencies?
- [ ] **DIP**: Do high-level modules depend on abstractions, not concrete implementations?
- [ ] **KISS**: Is the solution as simple as possible while meeting requirements?
- [ ] **DRY**: Is there any repeated code that could be extracted into reusable components?

### Automated Checks
```typescript
// Example: Automated complexity check
function checkComplexity(file: string): boolean {
  const complexity = calculateCyclomaticComplexity(file);
  return complexity <= 10; // Maximum complexity threshold
}

// Example: Duplication detection
function detectDuplication(files: string[]): DuplicationReport {
  const duplicates = findDuplicateCodeBlocks(files);
  return {
    hasDuplicates: duplicates.length > 0,
    duplicates: duplicates.map(dup => ({
      locations: dup.locations,
      lines: dup.lines,
      suggestion: 'Extract into shared utility function'
    }))
  };
}
```

### Best Practices Summary
1. **Single Responsibility**: One class, one job
2. **Open/Closed**: Extend, don't modify
3. **Liskov Substitution**: Subtypes must be substitutable
4. **Interface Segregation**: Small, focused interfaces
5. **Dependency Inversion**: Depend on abstractions
6. **Keep It Simple**: Choose simplicity over complexity
7. **Don't Repeat Yourself**: Extract common functionality
