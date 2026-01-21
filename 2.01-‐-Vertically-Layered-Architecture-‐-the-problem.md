# Vertically Layered Architecture: Why It Often Becomes a Problem

## What is vertically layered architecture?

Vertically layered architecture organizes code by **technical role**:

```
controller
service
repository
model
```

Each layer has a single responsibility:

* Controllers handle HTTP / UI
* Services contain business logic
* Repositories talk to the database
* Models hold data

At first glance, this feels clean and logical.

---

## Why teams adopt it

Vertically layered architecture is appealing because:

* It’s easy to explain
* It matches many frameworks out of the box (Spring, ASP.NET)
* New developers quickly learn “where files go”
* It looks organized in IDEs and diagrams

For **very small systems**, this can be fine.

---

## The core problem: behavior gets sliced apart

The main issue is **behavior is split across layers**.

Instead of reading one cohesive unit of logic, you must jump vertically through the system.

### Example: placing a bet in a card game

To understand *one* business action, you might need to open:

1. `BetController`
2. `BetService`
3. `AccountService`
4. `BetRepository`
5. `AccountRepository`

This causes **cognitive load** and makes changes risky.

---

## Example 1: Simple vertical layering in Java

### Controller

```java
class BetController {
    private final BetService betService;

    public void placeBet(int playerId, int amount) {
        betService.placeBet(playerId, amount);
    }
}
```

### Service

```java
class BetService {
    private final AccountService accountService;
    private final BetRepository betRepository;

    public void placeBet(int playerId, int amount) {
        accountService.withdraw(playerId, amount);
        betRepository.save(playerId, amount);
    }
}
```

### Another Service

```java
class AccountService {
    private final AccountRepository accountRepository;

    public void withdraw(int playerId, int amount) {
        accountRepository.updateBalance(playerId, -amount);
    }
}
```

### Repository

```java
class AccountRepository {
    public void updateBalance(int playerId, int delta) {
        // SQL update
    }
}
```

---

## What’s wrong here?

### 1. Business logic is fragmented

The **rules of placing a bet** are spread across:

* Controller
* BetService
* AccountService
* Repositories

There is **no single place** that explains:

* What a bet *means*
* What rules govern it
* What invariants must hold

---

### 2. Changes ripple vertically

A simple rule change like:

> “A player cannot bet more than their balance”

Requires edits across layers:

* Add a balance check
* Fetch balance from repository
* Decide where validation belongs
* Update tests in multiple packages

This increases **change cost**.

---

### 3. Services become “god classes”

Over time, service classes grow:

```java
class BetService {
    placeBet(...)
    cancelBet(...)
    settleBet(...)
    refundBet(...)
    auditBet(...)
    validateBet(...)
}
```

Services become:

* Large
* Hard to test
* Hard to reason about
* Procedural instead of object-oriented

---

### 4. Domain objects are anemic

Models often turn into data-only objects:

```java
class Account {
    int balance;
}
```

All logic lives in services:

```java
if (account.balance >= amount) {
    account.balance -= amount;
}
```

This leads to:

* Primitive obsession
* Feature envy
* Low cohesion

---

## Example 2: Testing pain

To test `placeBet`, you must mock *everything*:

```java
BetService service = new BetService(
    mock(AccountService.class),
    mock(BetRepository.class)
);
```

Tests become:

* Mock-heavy
* Implementation-coupled
* Brittle during refactoring

---

## Why this gets worse as systems grow

Vertically layered systems tend to:

* Favor **procedural flows** over behavior-rich objects
* Centralize logic in services
* Make domain concepts passive
* Encourage tight coupling across layers

As complexity increases, the architecture **fights the domain instead of modeling it**.

---

## Key insight

> **Vertical layering optimizes for file organization, not for understanding behavior.**

---

## When vertical layering *can* be acceptable

It can still work when:

* The system is very small
* Business rules are minimal
* Longevity is not a concern
* You’re building a short-lived CRUD app

---

## Summary

* Vertical layers split behavior across technical boundaries
* Understanding one use case requires jumping across files
* Business logic becomes fragmented
* Services grow large and procedural
* Testing and refactoring become harder over time

---

## Takeaway sentence

> **Vertically layered architecture scales files well, but it does not scale understanding.**
