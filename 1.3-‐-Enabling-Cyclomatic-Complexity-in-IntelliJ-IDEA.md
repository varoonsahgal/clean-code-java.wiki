# Handout: Cyclomatic Complexity in IntelliJ IDEA (Java)

This handout shows the **built-in** way to flag cyclomatic complexity problems in **Java** using IntelliJ IDEA’s inspections. No plugin is required for this feature.

---

## What IntelliJ uses for cyclomatic complexity (Java)

IntelliJ IDEA includes an inspection named **Overly complex method** under **Java → Method metrics**. It reports methods with “too many branch points” ([[JetBrains](https://www.jetbrains.com/help/inspectopedia/Java-Method-metrics.html?utm_source=chatgpt.com)][1]) and is controlled by a **Method complexity limit** setting ([[JetBrains](https://www.jetbrains.com/help/inspectopedia/OverlyComplexMethod.html?utm_source=chatgpt.com)][2]).

In practice:

* The inspection is a **cyclomatic-complexity threshold** check (default limit is **10**) ([[JetBrains](https://www.jetbrains.com/help/inspectopedia/OverlyComplexMethod.html?utm_source=chatgpt.com)][2])
* Methods above the limit are reported as problems during inspections or inline highlighting.

---

## Enable and configure the Java cyclomatic complexity inspection

1. Open:

   * **IntelliJ IDEA → Settings** (Windows/Linux)
   * **IntelliJ IDEA → Preferences** (macOS)

2. Go to:
   **Editor → Inspections**

3. In the search box, type:
   **overly complex**

4. Make sure you select the **Java** version (not Groovy):

   * Expand: **Java → Method metrics**
   * Check: **Overly complex method**

   (You may also see a similarly named inspection under Groovy; for Java code you want the one under **Java → Method metrics**.)

5. Set the threshold:

   * In the right panel, set **Method complexity limit** to your desired max (example: 10, 8, or 5).
     The documented default is **10**. ([[JetBrains](https://www.jetbrains.com/help/inspectopedia/OverlyComplexMethod.html?utm_source=chatgpt.com)][2])

6. Click **OK** (or **Apply**).

---

## Run it and get results (two reliable ways)

### Option A: Run the inspection by name (fastest)

1. Open the Java file (or any file in the project).
2. Use:
   **Code → Analyze Code → Run Inspection by Name…**
3. Type:
   **Overly complex method**
4. Choose the inspection, then select the scope (current file or whole project).

This workflow is documented by [JetBrains](https://www.jetbrains.com/help/idea/running-inspections.html?utm_source=chatgpt.com). ([JetBrains][3])

---

### Option B: Inspect a file/package/project (best when you want a report)

1. Go to:
   **Code → Inspect Code…**
2. Choose scope:

   * Whole project, or
   * Current file (e.g., `Game.java`), or
   * A package/module scope
3. Run inspections and view results in the Inspection tool window.

[JetBrains](https://www.jetbrains.com/help/idea/code-inspection.html?utm_source=chatgpt.com) documents inspection runs and scopes. ([JetBrains][4])

---

## What you should see when it works

* Methods that exceed the limit will show up as a **problem** (warning) in:

  * the editor (highlighting), and/or
  * the **Problems** window, and/or
  * the **Inspection Results** tool window after “Inspect Code”.

The inspection is explicitly described as reporting methods with too-high cyclomatic complexity. ([[JetBrains](https://www.jetbrains.com/help/inspectopedia/OverlyComplexMethod.html?utm_source=chatgpt.com)][2])

---

## Troubleshooting (when you see “did not find anything”)

If you run the inspection and get no results:

1. **You enabled the Groovy version instead of Java**

   * Re-check: **Java → Method metrics → Overly complex method** ([[JetBrains](https://www.jetbrains.com/help/inspectopedia/Java-Method-metrics.html?utm_source=chatgpt.com)][1])

2. **Your limit isn’t actually exceeded**

   * If the method’s cyclomatic complexity is ≤ the limit, the inspection will report nothing.
   * Temporarily set the limit to **1** to confirm the inspection is being applied.

3. **You ran the wrong scope**

   * Ensure you selected the correct file/package/project in the scope dialog. ([[JetBrains](https://www.jetbrains.com/help/idea/running-inspections.html?utm_source=chatgpt.com)][3])

4. **The inspection is disabled in the active profile**

   * Confirm the inspection checkbox is enabled in the same profile shown at the top of the Inspections settings screen.

---

## Important limitation (what this feature does and doesn’t do)

* This built-in inspection is great for **enforcing a threshold** (“flag anything above 10”).
* If you need a full metrics dashboard (sortable complexity for every method/class), you typically use external tooling (e.g., Qodana/Sonar) or a metrics plugin. JetBrains explicitly discusses using this inspection threshold as a way to manage cyclomatic complexity. ([[The JetBrains Blog](https://blog.jetbrains.com/qodana/2023/10/top-6-code-quality-metrics-to-empower-your-team/?utm_source=chatgpt.com)][5])

[1]: https://www.jetbrains.com/help/inspectopedia/Java-Method-metrics.html?utm_source=chatgpt.com "Method metrics | Inspectopedia"
[2]: https://www.jetbrains.com/help/inspectopedia/OverlyComplexMethod.html?utm_source=chatgpt.com "Overly complex method | Inspectopedia Documentation"
[3]: https://www.jetbrains.com/help/idea/running-inspections.html?utm_source=chatgpt.com "Run inspections | IntelliJ IDEA Documentation"
[4]: https://www.jetbrains.com/help/idea/code-inspection.html?utm_source=chatgpt.com "Code inspections | IntelliJ IDEA Documentation"
[5]: https://blog.jetbrains.com/qodana/2023/10/top-6-code-quality-metrics-to-empower-your-team/?utm_source=chatgpt.com "Top 6 Code Quality Metrics to Empower Your Team"