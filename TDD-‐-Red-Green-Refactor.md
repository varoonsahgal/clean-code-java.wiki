# 🧪 Test-Driven Development (TDD)

## What Is TDD?

**Test-Driven Development (TDD)** is a disciplined way of writing software where:

> **Tests drive the design of your code.**

Instead of writing code first and testing later, you:

1. Write a test that describes a small piece of behavior
2. Watch it fail
3. Write the minimum code to make it pass
4. Improve the design without changing behavior

TDD is not about testing at the end.
It is about **designing code incrementally and safely**.

---

## Why Use TDD?

TDD helps you:

* Design **small, focused methods**
* Create **loosely coupled** code
* Catch regressions immediately
* Refactor aggressively with confidence
* Avoid speculative or unnecessary code

Most importantly:

> **TDD replaces guesswork with fast, continuous feedback.**

---

## The Red → Green → Refactor Cycle

TDD is built around a tight, repeating loop:

**Red → Green → Refactor**

You repeat this cycle dozens or hundreds of times while building a system.

Also read here for an authoritative reference: https://martinfowler.com/bliki/TestDrivenDevelopment.html


---

## 🔴 Step 1: Red — Write a Failing Test

### What “Red” Means

* You write a **new test**
* You run the test suite
* The new test **fails**

This failure is **intentional and required**.

If a test passes immediately, it provides no useful information.

---

### What the Test Should Do

A TDD test should:

* Describe **one small behavior**
* Be easy to read
* Be deterministic
* Fail for a clear, understandable reason

Example:

```java
@Test
public void addsTwoNumbers() {
  Calculator calculator = new Calculator();

  int result = calculator.add(2, 3);

  assertThat(result).isEqualTo(5);
}
```

At this stage:

* `Calculator` may not exist
* `add()` may not exist
* The test may not compile

That is correct.

---

## ❗ Why We Do NOT Want the Test to Pass Initially

This rule is fundamental to TDD.

### 1. A Passing Test Proves Nothing

If a test passes immediately, you do **not** know that:

* The test is asserting the right behavior
* The assertion is meaningful
* The code under test is actually being exercised

A passing test could mean:

* The assertion is wrong
* The test is incomplete
* The code returns a default or hardcoded value
* The test is not connected to the behavior at all

A failing test proves the test can **detect a problem**.

---

### 2. Red Confirms the Test Is Wired Correctly

When a test fails, you know:

* The test ran
* The assertion executed
* The failure is real and observable

Without seeing red first, a green result is untrustworthy.

---

### 3. Red Prevents False Confidence

A green test without a prior failure creates **false confidence**.

Developers may assume:

* “This works”
* “The test covers it”
* “It’s safe to refactor”

But without a failing baseline, you do not know if the test would ever fail when behavior breaks.

---

### 4. Red Locks In Intent

A failing test explicitly states:

> “This behavior does not exist yet.”

That intent:

* Justifies the code you are about to write
* Prevents speculative features
* Keeps the implementation focused

---

### 5. Red Forces Minimal Design

When a test fails, the natural question becomes:

> “What is the smallest change I can make to pass this test?”

That mindset:

* Avoids overengineering
* Keeps methods small
* Delays generalization until it is needed

---

### 6. If the Test Passes First, This Is Not TDD

Allowing tests to pass initially turns TDD into:

* Test-after development
* Coverage-driven testing
* Or test decoration

Those are valid techniques—but they are **not TDD**.

---

### 7. The One Legitimate Exception

A test may pass initially **only when**:

* You are writing a **characterization or regression test**
* The behavior already exists
* You are documenting current behavior

This is not TDD—it is **behavior capture**.

The distinction matters.

---

## 🟢 Step 2: Green — Make the Test Pass

Once the test fails, write the **minimum code** needed to make it pass.

Example:

```java
public class Calculator {
  public int add(int a, int b) {
    return 5;
  }
}
```

This is intentionally incomplete—and acceptable.

---

### Rules of Green

* Write the smallest amount of code
* Do not generalize yet
* Do not refactor yet
* Get back to green quickly

---

## 🔵 Step 3: Refactor — Improve the Design

Refactoring means:

> Changing the **structure** of the code without changing its **behavior**

The green tests act as a **safety net**.

Common refactorings include:

* Removing duplication
* Renaming methods
* Extracting methods
* Introducing domain types
* Simplifying conditionals

Example:

```java
public class Calculator {
  public int add(int a, int b) {
    return a + b;
  }
}
```

Tests still pass → behavior unchanged → refactor successful.

---

## 🔁 The Cycle Repeats

After refactoring:

1. Write the next failing test
2. Make it pass
3. Refactor again

This cycle often repeats every **minutes or even seconds**.

That speed is a feature.

---

## TDD vs Characterization Tests

These serve different purposes.

### Characterization Tests

* Used for existing or legacy code
* Capture current behavior
* Enable safe refactoring
* Behavior may be imperfect but preserved

### TDD Tests

* Used for new behavior
* Drive design decisions
* Shape APIs and structure
* Behavior is intentional

In practice:

* Teams often **characterize first**
* Then switch to **TDD** for new development

---

## Final Takeaways

* Red → Green → Refactor is non-negotiable
* A test that never failed cannot be trusted
* Tests are a **design tool**, not just verification
* Refactoring is safe *because* of tests
* Small steps beat large rewrites

> **If you never saw the test fail, you don’t actually know why it passed.**
