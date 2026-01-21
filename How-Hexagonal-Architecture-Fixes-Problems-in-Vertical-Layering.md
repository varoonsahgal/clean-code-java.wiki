# How Hexagonal Architecture Fixes Problems in Vertical Layering

## Recap: what went wrong with vertical layering

From the previous section, vertically layered architecture caused:

* Business behavior spread across controllers, services, and repositories
* “God services” that grow endlessly
* Anemic domain objects
* Tests that require heavy mocking
* Changes that ripple vertically through layers

The root cause wasn’t *layers themselves* — it was **organizing by technical concern instead of business behavior**.

---

## What is hexagonal architecture?

Hexagonal architecture (also called **Ports and Adapters**) reorganizes the system around **the domain**, not the framework.

At a high level:

```
        UI / REST / CLI
              |
           [ Adapter ]
              |
        ---- Port ----
        |             |
        |   DOMAIN    |
        |             |
        ---- Port ----
              |
           [ Adapter ]
              |
        Database / External Systems
```

### Core idea

> **The domain owns the rules. Everything else is replaceable.**

---

## Key structural shift

### Vertical layering asks:

> “What kind of thing is this file?”

### Hexagonal architecture asks:

> “What business capability does this belong to?”

---

## Example: betting logic revisited (vertical vs hexagonal)

### Vertical version (problematic recap)

* `BetController`
* `BetService`
* `AccountService`
* `BetRepository`
* `AccountRepository`

Business rules are scattered.

---

## Hexagonal version: domain-first

### Step 1: Model the domain behavior explicitly

```java
class Account {
    private int balance;

    public Account(int balance) {
        this.balance = balance;
    }

    public void withdraw(int amount) {
        if (amount > balance) {
            throw new IllegalStateException("Insufficient balance");
        }
        balance -= amount;
    }

    public int balance() {
        return balance;
    }
}
```

✅ **Rules live with the data they govern**

---

### Step 2: Express the use case as an application service

```java
class PlaceBet {
    private final AccountRepository accountRepository;
    private final BetRepository betRepository;

    public PlaceBet(AccountRepository accountRepository,
                    BetRepository betRepository) {
        this.accountRepository = accountRepository;
        this.betRepository = betRepository;
    }

    public void execute(int playerId, int amount) {
        Account account = accountRepository.load(playerId);
        account.withdraw(amount);
        betRepository.save(playerId, amount);
        accountRepository.save(account);
    }
}
```

This class:

* Represents **one business capability**
* Reads top-to-bottom like a story
* Is small and focused

---

## Where did the layers go?

They didn’t disappear — they **moved outward**.

### Ports (interfaces owned by the domain)

```java
interface AccountRepository {
    Account load(int playerId);
    void save(Account account);
}

interface BetRepository {
    void save(int playerId, int amount);
}
```

These are **domain-defined contracts**, not infrastructure details.

---

### Adapters (infrastructure details)

```java
class JdbcAccountRepository implements AccountRepository {
    public Account load(int playerId) {
        // SQL logic
        return new Account(100);
    }

    public void save(Account account) {
        // SQL update
    }
}
```

The domain **does not care** that this is JDBC.

---

## How this fixes the earlier problems

### 1. Behavior is no longer fragmented

To understand “place a bet” you open:

* `PlaceBet`
* `Account`

That’s it.

No controller hopping.
No service chains.

---

### 2. Domain logic lives in domain objects

Instead of:

```java
if (account.balance >= amount) {
    account.balance -= amount;
}
```

You get:

```java
account.withdraw(amount);
```

This:

* Eliminates feature envy
* Eliminates primitive obsession
* Improves cohesion

---

### 3. Services stay small and stable

Instead of one massive `BetService`, you get:

```java
PlaceBet
CancelBet
SettleBet
RefundBet
```

Each use case:

* Has one reason to change
* Is easy to delete, test, or replace

---

### 4. Testing becomes simple and meaningful

```java
AccountRepository fakeAccountRepo = new InMemoryAccountRepository();
BetRepository fakeBetRepo = new InMemoryBetRepository();

PlaceBet useCase = new PlaceBet(fakeAccountRepo, fakeBetRepo);

useCase.execute(1, 50);
```

Tests:

* Use real domain logic
* Avoid mocking frameworks
* Break less during refactors

---

### 5. Infrastructure becomes optional

Want to:

* Swap REST for CLI?
* Replace JDBC with Mongo?
* Add messaging?

No domain code changes.

Adapters change — **core logic stays intact**.

---

## Mental model: inversion of control done right

### Vertical layering:

> Framework → Services → Domain

### Hexagonal architecture:

> Domain → Ports → Adapters → Framework

The direction of dependency is reversed.

---

## When hexagonal architecture shines

Hexagonal architecture is especially valuable when:

* Business rules matter
* The system will evolve over time
* Testability is important
* Multiple delivery mechanisms exist (API, batch, CLI)
* You want refactoring safety

---

## Common misconception

❌ Hexagonal architecture is **not**:

* Overengineering
* Just adding interfaces
* Only for “big systems”

✅ It’s about **protecting business logic from accidental complexity**

---

## Summary

* Vertical layering organizes by technical concern
* Hexagonal architecture organizes by behavior
* Domain logic becomes cohesive and expressive
* Use cases become explicit
* Infrastructure becomes replaceable
* Testing becomes simpler and more reliable

---

## Takeaway sentence

> **Hexagonal architecture fixes vertical layering by putting business behavior at the center and forcing everything else to adapt to it.**

(Next logical step: seeing how this architecture naturally exposes **seams** that make refactoring and testing safer.)
