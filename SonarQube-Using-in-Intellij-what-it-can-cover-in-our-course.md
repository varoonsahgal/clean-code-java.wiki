# Student Handout: What SonarLint Can Cover in a “Quality Code” Outline (IntelliJ + Java)

SonarLint in IntelliJ (now branded “SonarQube for IDE” by Sonar) is a static analysis tool that flags issues in code as you work, primarily across these categories: **Bugs, Vulnerabilities, Security Hotspots, and Code Smells**. ([[JetBrains Marketplace](https://plugins.jetbrains.com/plugin/7973-sonarqube-for-ide?utm_source=chatgpt.com)][1])

This handout maps those capabilities to common “Quality Code” outline topics, and clarifies what SonarLint does not cover by itself.

---

## What SonarLint covers well

### 1) Identifying security vulnerabilities and bugs

Sonar’s Java ruleset is explicitly organized around:

* **Bugs** (likely defects)
* **Vulnerabilities** (security issues that are clearly exploitable)
* **Security Hotspots** (security-sensitive code that needs review)
* **Code Smells** (maintainability issues) ([[SonarSource Rules](https://rules.sonarsource.com/java/tag/suspicious/rspec-4144/?utm_source=chatgpt.com)][2])

This directly supports an outline bullet like:

* “Utilizing static analysis tools to identify security vulnerabilities and bugs”

Examples of what it commonly catches (category-dependent):

* risky cryptography usage or insecure patterns (often “Vulnerability” / “Hotspot”)
* null handling and suspicious logic (often “Bug”)
* misuse of APIs and error-prone constructs (often “Bug”)
* “security review needed” patterns (often “Security Hotspot”) ([[SonarSource Rules](https://rules.sonarsource.com/java/tag/suspicious/rspec-4144/?utm_source=chatgpt.com)][2])

---

### 2) Code smells tied to maintainability

Sonar’s “Code Smells” are rules aimed at improving maintainability and readability (examples: overly complex conditions, dead code, confusing logic). ([[SonarSource Rules](https://rules.sonarsource.com/java/tag/suspicious/rspec-4144/?utm_source=chatgpt.com)][2])

This supports outline items like:

* “Improve readability and maintainability”
* “Spot refactoring candidates”
* “Reduce technical debt signals”

---

### 3) Complexity-related guidance (indirectly)

Sonar rules include many checks that correlate strongly with complexity:

* deep nesting
* large methods
* complex boolean conditions
* long parameter lists
* switch/if ladders that should be simplified

These don’t always show “Cyclomatic Complexity = X” as a single metric in the IDE, but they do flag the code patterns that typically raise it. ([[SonarSource Rules](https://rules.sonarsource.com/java/tag/suspicious/rspec-4144/?utm_source=chatgpt.com)][2])

This supports outline items like:

* “Reduce complexity”
* “Refactor hard-to-test methods”
* “Control branching and nesting”

---

### 4) Consistent rules across a team (Connected Mode)

If you connect the IDE to SonarQube Server or SonarQube Cloud (“Connected Mode”), SonarQube for IntelliJ can align what you see locally with the team’s Quality Profile so everyone gets consistent feedback while coding. ([[Sonar Documentation](https://docs.sonarsource.com/sonarqube-for-intellij/connect-your-ide/connected-mode?utm_source=chatgpt.com)][3])

This supports outline items like:

* “Enforce standards consistently”
* “Reduce review churn”
* “Shift-left quality and security”

---

## What SonarLint does not cover (by itself)

### 1) Maintainability Index (MI) as a numeric score

Maintainability Index (MI) is a specific composite metric (often based on LOC, cyclomatic complexity, Halstead volume). SonarLint/SonarQube for IDE is primarily rule-based findings (bugs/vulns/smells/hotspots), not “MI = 30” style scoring.

If the outline includes:

* “Interpreting maintainability indices”
  That’s better covered by tools like MetricsTree (in-IDE metrics) or broader platforms that explicitly report MI.

---

### 2) Test coverage, mutation testing, runtime profiling

SonarLint does not measure:

* unit test coverage
* runtime performance
* profiling results

Those come from test tooling (JUnit + coverage tool) and profilers, not static analysis.

---

### 3) Dependency CVEs as a primary feature

Some ecosystems use Sonar tooling plus other integrations for dependency risk, but if your outline has:

* “Dependency vulnerability scanning”
  that’s typically better covered by Snyk/OWASP Dependency-Check/Dependabot-style tooling.

---

## Quick mapping to a typical Quality Code outline

SonarLint covers strongly:

* Static analysis to find bugs
* Static analysis to find security issues (vulnerabilities + hotspots)
* Maintainability-driven refactoring prompts (code smells)
* Complexity-related refactoring prompts (nesting/conditions/method size)
* Consistent rules across a team via Connected Mode ([[JetBrains Marketplace](https://plugins.jetbrains.com/plugin/7973-sonarqube-for-ide?utm_source=chatgpt.com)][1])

SonarLint does not directly cover:

* Maintainability Index (numeric MI)
* Test coverage/profiling
* Full dependency CVE management

---

## Practical way to use it in a Quality Code workflow

1. Run SonarLint continuously while coding to catch bugs/vulns/smells early. ([[JetBrains Marketplace](https://plugins.jetbrains.com/plugin/7973-sonarqube-for-ide?utm_source=chatgpt.com)][1])
2. When SonarLint flags a hotspot or vulnerability, treat it as “fix now” or “review now,” depending on category. ([[SonarSource Rules](https://rules.sonarsource.com/java/tag/suspicious/rspec-4144/?utm_source=chatgpt.com)][2])
3. When it flags code smells tied to complexity, refactor and re-run until warnings drop.
4. Use Connected Mode so “quality” is defined by the team profile, not personal preference. ([[Sonar Documentation](https://docs.sonarsource.com/sonarqube-for-intellij/connect-your-ide/connected-mode?utm_source=chatgpt.com)][3])

[1]: https://plugins.jetbrains.com/plugin/7973-sonarqube-for-ide?utm_source=chatgpt.com "SonarQube for IDE"
[2]: https://rules.sonarsource.com/java/tag/suspicious/rspec-4144/?utm_source=chatgpt.com "Java static code analysis | suspicious"
[3]: https://docs.sonarsource.com/sonarqube-for-intellij/connect-your-ide/connected-mode?utm_source=chatgpt.com "Connected mode | Intellij"