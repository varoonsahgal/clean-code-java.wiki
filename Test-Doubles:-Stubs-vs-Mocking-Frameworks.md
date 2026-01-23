# 🧪 Test Doubles: Stubs vs Mocking Frameworks

When writing tests, we often replace real dependencies with **test doubles** to gain control, speed, and determinism.

Two common approaches are:

* **Hand-written stubs**
* **Mocking frameworks** (e.g., Mockito)

Both are useful—but for **very different reasons**.

---

## What Is a Stub?

A **stub** is a simple, hand-written replacement for a real dependency that:

* Returns **predictable data**
* Contains **no logic beyond what the test needs**
* Exists solely to support the test

Example (hand-written stub):

```java
class StubDeck extends Deck {
  private final List<Card> cards;
  private int index = 0;

  StubDeck(List<Card> cards) {
    this.cards = cards;
  }

  @Override
  public Card draw() {
    return cards.get(index++);
  }
}
```

The stub:

* Does not verify interactions
* Does not assert behavior
* Simply provides data

---

## What Is a Mock (via a Mocking Framework)?

A **mock** is a dynamically generated test double created by a framework that:

* Can return values
* Can **verify interactions**
* Often requires configuration

Example (Mockito-style):

```java
Deck deck = mock(Deck.class);
when(deck.draw()).thenReturn(card1, card2, card3);
```

Mocks are often used to assert *how* a dependency was used, not just *what* it returned.

---

# 👍 Using Stubs — The Good

### 1. Tests Read Like the Domain

Hand-written stubs:

* Use real types
* Use real constructors
* Make intent explicit

```java
new StubDeck(List.of(
  new Card(...),
  new Card(...)
));
```

This reads like **game setup**, not test plumbing.

---

### 2. No Hidden Behavior

With stubs:

* All behavior is visible in the code
* No magic defaults
* No framework assumptions

What you see is what the test does.

---

### 3. Encourages Better Design

If a stub is hard to write, it often means:

* The dependency has too many responsibilities
* The API is awkward
* The class is doing too much

Stubs **expose design problems early**.

---

### 4. Stable, Low-Maintenance Tests

Stubs:

* Don’t break when internal interactions change
* Are resilient to refactors
* Only fail when behavior changes

This makes tests **less brittle**.

---

### 5. Excellent for Domain Logic

Stubs shine when testing:

* Business rules
* State-based behavior
* Deterministic flows

They align naturally with **TDD**.

---

# 👎 Using Stubs — The Bad

### 1. More Code to Write

Hand-written stubs:

* Require creating classes
* Add test code volume
* Can feel verbose

For very small or trivial dependencies, this can feel heavy.

---

### 2. Not Ideal for Interaction Verification

Stubs are not good at answering:

* “Was this method called?”
* “How many times?”
* “In what order?”

If interaction is the thing you care about, stubs may be insufficient.

---

# 👍 Using Mocking Frameworks — The Good

### 1. Fast to Set Up

Mocks are quick:

```java
when(service.fetch()).thenReturn(data);
```

No new class required.

---

### 2. Excellent for Interaction Testing

Mocks shine when you need to verify:

```java
verify(service).sendEmail();
```

This is useful for:

* Event dispatch
* Logging
* Notifications
* Side-effect orchestration

---

### 3. Useful for Legacy Code

Mocking frameworks can:

* Mock unmodifiable code
* Work around hard-wired dependencies
* Help you get tests in place quickly

They are often **transitional tools**.

---

# 👎 Using Mocking Frameworks — The Bad

### 1. Tests Become Implementation-Coupled

Mock-heavy tests often assert:

* Which methods were called
* How many times
* In what order

These tests break when:

* You refactor internals
* You change structure but not behavior

This leads to **brittle tests**.

---

### 2. Tests Read Like Framework Code, Not Domain Code

Compare:

```java
verify(repo).save(any());
```

vs:

```java
assertThat(result).isEqualTo(EXPECTED);
```

Mock-heavy tests emphasize **how** code works, not **what** it does.

---

### 3. Easy to Overuse (and Abuse)

Mocks make it easy to:

* Mock everything
* Test interactions instead of outcomes
* Lock in bad designs

This often hides design problems instead of revealing them.

---

### 4. Can Encourage Procedural Thinking

Mocking frameworks often push developers toward:

* “Did this method get called?”
* “Did this dependency do X?”

Instead of:

* “Did the system produce the right result?”

---

# 🧠 When to Use Which (Rule of Thumb)

### Prefer **Stubs** When:

* Testing domain logic
* Verifying outcomes or state
* Using TDD
* You want readable, durable tests

> **Default choice for business logic**

---

### Prefer **Mocks** When:

* Testing coordination or orchestration
* Verifying side effects
* Dealing with legacy code
* Interactions *are* the behavior

> **Use sparingly and intentionally**

---

# 🚨 Common Anti-Patterns

❌ Mocking value objects
❌ Mocking collections
❌ Mocking classes you own
❌ Mocking everything by default
❌ Tests that assert only `verify(...)`

---

# Final Takeaway

> **Stubs help you design better code.
> Mocks help you survive difficult code.**

Use stubs to **build** systems.
Use mocks to **contain damage**.

Well-designed code naturally leads to fewer mocks—and better tests.
