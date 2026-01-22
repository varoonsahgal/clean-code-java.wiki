Below is a **clear, detailed, student-ready handout** on **Test-Driven Development (TDD)** and the **Red → Green → Refactor** cycle.
It is written to be directly reusable in course materials and assumes professional, production-level development.

---

# 🧪 Test-Driven Development (TDD)

## What Is TDD?

**Test-Driven Development (TDD)** is a disciplined way of writing software where:

> **Tests drive the design of your code.**

Instead of writing code first and testing later, you:

1. Write a test that describes a small piece of behavior
2. Watch it fail
3. Write the minimum code to make it pass
4. Improve the design without changing behavior

TDD is not about testing for correctness at the end.
It is about **designing code incrementally and safely**.

---

## Why Use TDD?

TDD helps you:

* Design **smaller, more focused methods**
* Create **loosely coupled** code
* Catch regressions immediately
* Refactor aggressively with confidence
* Avoid over-engineering

Most importantly:

> **TDD replaces guesswork with feedback.**

---

## The Red → Green → Refactor Cycle

TDD is built around a tight, repeating loop called **Red → Green → Refactor**.

You repeat this cycle dozens or hundreds of times while building a system.

---

## 🔴 Step 1: Red — Write a Failing Test

### What “Red” Means

* You write a **new test**
* You run the tests
* The new test **fails**

This is intentional and required.

If the test passes immediately, one of these is true:

* The behavior already exists
* The test is wrong
* You’re testing nothing meaningful

---

### What Should the Test Do?

A TDD test should:

* Describe **one small behavior**
* Be easy to read
* Be deterministic
* Fail for the *right reason*

Example (Java):

```java
@Test
public void addsTwoNumbers() {
  Calculator calculator = new Calculator();

  int result = calculator.add(2, 3);

  assertThat(result).isEqualTo(5);
}
```

At this point:

* `Calculator` may not exist
* `add()` may not exist
* The test should **not compile or should fail**

That’s correct.

---

### Key Rules of Red

* Write **only one new test at a time**
* Do not write production code yet
* Do not “fix ahead”
* Let the test define the need

---

## 🟢 Step 2: Green — Make the Test Pass

### What “Green” Means

Now you write **just enough code** to make the test pass.

Nothing more.

Example:

```java
public class Calculator {
  public int add(int a, int b) {
    return 5;
  }
}
```

Yes—this is obviously wrong in the general case.

And that’s okay.

---

### Why This Is Allowed

In TDD:

* **Correctness comes later**
* **Feedback comes now**
* The test suite will force correctness over time

You are optimizing for:

* Speed of feedback
* Simplicity
* Focus

---

### Key Rules of Green

* Write the **minimum code**
* Do not generalize yet
* Do not refactor yet
* Get back to green as fast as possible

---

## 🔵 Step 3: Refactor — Improve the Design

### What “Refactor” Means

Refactoring is:

> Changing the **structure** of the code without changing its **behavior**

Because the tests are green, they act as a **safety net**.

---

### Common Refactorings

During this phase you might:

* Remove duplication
* Rename methods or variables
* Extract methods
* Introduce domain types
* Simplify conditionals
* Improve readability

Example refactor:

```java
public class Calculator {
  public int add(int a, int b) {
    return a + b;
  }
}
```

Tests still pass → behavior unchanged → refactor successful.

---

### Rules of Refactor

* **Do not add new behavior**
* **Do not change tests**
* Stop if a test fails
* Keep improvements small

---

## 🔁 The Cycle Repeats

After refactoring:

1. Write the next failing test
2. Make it pass
3. Refactor again

This cycle may repeat every **30 seconds to 5 minutes**.

That frequency is a feature, not a bug.

---

## TDD Is NOT…

Let’s be very clear about common misunderstandings.

❌ TDD is **not**:

* Writing all tests up front
* Writing perfect tests
* About 100% coverage
* Only for greenfield projects
* A replacement for design thinking

✅ TDD **is**:

* A design technique
* A feedback loop
* A way to control complexity
* A refactoring enabler

---

## TDD vs Characterization Tests

These are related but different techniques.

### Characterization Tests

* Used for **existing / legacy code**
* Capture current behavior
* Enable safe refactoring
* Behavior may be “ugly” but preserved

### TDD Tests

* Used for **new behavior**
* Drive design forward
* Influence structure and APIs
* Behavior is intentional

In practice, teams often:

* **Characterize first**
* Then switch to **TDD** for new features

---

## Why TDD Leads to Better Design

When done correctly, TDD naturally encourages:

* Smaller classes
* Fewer dependencies
* Better abstractions
* Clearer APIs
* Domain-driven thinking

This happens because:

> Code that is hard to test is usually poorly designed.

TDD exposes that friction early—when it’s cheap to fix.

---

## When TDD Feels Hard

That’s normal.

Common signals:

* “This is painful to test”
* “I need to mock everything”
* “I don’t know what to test next”

These are **design signals**, not failures.

They often mean:

* Responsibilities are mixed
* Dependencies are leaking
* Abstractions are unclear

TDD doesn’t cause these problems—it **reveals** them.

---

## Final Takeaways

* TDD is a **cycle**, not a phase
* Red → Green → Refactor is **non-negotiable**
* Tests are a **design tool**, not just verification
* Refactoring is safe *because* of tests
* Small steps beat big rewrites

> **Write tests to discover design.
> Use tests to protect design.
> Refactor relentlessly.**
