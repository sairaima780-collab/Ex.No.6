# Experiment 06: AI-Assisted Programming and Debugging Using Multiple AI Tools

**Date:** 30-11-2026  
**Registration Number:** 212225040359

## 1. Aim

To explore the use of multiple AI tools as programming assistants by applying the persona prompting pattern to a practical application. The experiment involves generating equivalent programs in Python, C, and Java, reviewing and debugging the generated code, optimizing its implementation, analysing time and space complexity, generating unit tests, and comparing AI-assisted programming with manual coding.

## 2. Problem Statement

Writing a program is not limited to getting code that compiles. A useful implementation should also satisfy the requirements, handle invalid inputs, be understandable, use resources appropriately, and be supported by meaningful tests.

AI coding assistants can help generate and explain code, but their suggestions may contain logical errors, language-specific issues, inefficient approaches, or assumptions that were never part of the requirements. This experiment examines how multiple AI tools support the programming process and how much human review is still necessary.

## 3. Selected Application

### Student Performance Analyzer

For a consistent comparison across Python, C, and Java, this report uses a small Student Performance Analyzer as the example application. It can be replaced with another application relevant to the student's interests, provided the same requirements are used for all languages and AI tools.

**Application objective:** Read a student's marks in a fixed set of subjects, validate the values, calculate the total and average, determine the result and grade, and display a clear report.

### 3.1 Functional Requirements

1. Accept a student name or identifier.
2. Accept marks for five subjects.
3. Validate that every mark is numeric and lies between 0 and 100, inclusive.
4. Calculate the total marks and average.
5. Determine pass or fail using a minimum pass mark of 35 in every subject.
6. Assign a grade based on the average:
   - A: 90–100
   - B: 80–89.99
   - C: 70–79.99
   - D: 60–69.99
   - E: 50–59.99
   - F: below 50
7. Display the student's details, subject marks, total, average, pass/fail status, and grade.
8. Reject invalid input with a useful message rather than producing an incorrect report.

**Important rule:** A student who scores below 35 in even one subject must be marked as FAIL, regardless of the average. The grade may still be calculated from the average, but the overall result must clearly show the failed status.

### 3.2 Constraints

- Use the same requirements and sample inputs in all three languages.
- Use only standard language features and libraries unless an additional dependency is explicitly documented.
- Avoid hard-coded results.
- Handle invalid input safely.
- Keep the implementation readable and modular.
- Do not claim that code works until it has actually been compiled or executed.

### 3.3 Sample Test Data

Use these as test inputs, not as claimed execution results.

| Test case | Marks for five subjects | Purpose |
|---|---|---|
| T1 | 90, 85, 92, 88, 95 | High scores |
| T2 | 75, 68, 81, 70, 79 | Ordinary passing case |
| T3 | 35, 40, 55, 60, 70 | Boundary pass mark |
| T4 | 34, 90, 90, 90, 90 | One subject below pass mark |
| T5 | 0, 0, 0, 0, 0 | Minimum valid marks |
| T6 | 100, 100, 100, 100, 100 | Maximum valid marks |
| T7 | -1, 70, 80, 90, 60 | Negative mark |
| T8 | 101, 70, 80, 90, 60 | Mark above maximum |
| T9 | abc, 70, 80, 90, 60 | Non-numeric input |

For T7–T9, the expected behaviour is to reject the invalid input and explain the issue. The program should not calculate a normal result from invalid marks.

## 4. Objectives

1. Understand how persona prompting can guide AI-generated code.
2. Use more than one AI tool to generate code for the same application.
3. Generate equivalent implementations in Python, C, and Java.
4. Compare the structure, correctness, readability, and maintainability of generated programs.
5. Identify syntax errors, runtime errors, logical bugs, and input-validation problems.
6. Ask AI tools to suggest fixes and optimization opportunities.
7. Analyse the time and space complexity of the implementations.
8. Generate and review unit tests for normal, boundary, and invalid inputs.
9. Compare AI-assisted development with an independently written manual implementation.
10. Evaluate the usefulness and limitations of AI coding assistance.

## 5. AI Tools and Development Environment

Record the actual tools and versions used. More than one AI tool must be tested.

| Tool / environment | Details to record |
|---|---|
| AI Tool 1 | [Name, model/version if visible] |
| AI Tool 2 | [Name, model/version if visible] |
| Optional AI Tool 3 | [Name, model/version if used] |
| Python environment | [Python version and IDE/editor] |
| C environment | [Compiler and version, IDE/editor] |
| Java environment | [JDK version and IDE/editor] |
| Testing method | [Manual tests / unit testing framework / both] |
| Operating system | [OS and version] |

Do not assume that different products use different underlying models. Record the displayed product and model information where available.

## 6. Persona Pattern in Programming

The persona pattern assigns the AI a relevant professional role so that the response is framed around a particular type of expertise. In this experiment, the AI is asked to behave like a software developer, code reviewer, debugging engineer, performance analyst, or test engineer depending on the task.

A persona is not a guarantee of correctness. The generated code and explanations must still be inspected and tested.

### 6.1 Prompt Components

A useful programming prompt should define:

- **Persona:** The role the AI should take.
- **Context:** The application and its requirements.
- **Task:** The exact programming or analysis work requested.
- **Constraints:** Language, libraries, input rules, edge cases, and limitations.
- **Expected output:** Code, explanation, tests, complexity analysis, or a review.

## 7. Experimental Workflow

```mermaid
flowchart TD
    A[Select application and define requirements] --> B[Prepare common specification and test data]
    B --> C[Choose multiple AI tools]
    C --> D[Use persona prompts for Python, C and Java]
    D --> E[Save generated code and prompts]
    E --> F[Compile or execute each implementation]
    F --> G[Record errors and incorrect behaviour]
    G --> H[Ask AI to debug and optimize]
    H --> I[Review complexity and generate unit tests]
    I --> J[Implement the same requirements manually]
    J --> K[Compare AI-assisted and manual approaches]
    K --> L[Analyse evidence and prepare conclusion]
```

### 7.1 Fair Comparison Procedure

1. Finalize the requirements before generating any code.
2. Use the same specification and test cases for every AI tool.
3. Record the exact prompt and the complete response from each tool.
4. Start separate conversations for independent trials to avoid one tool's answer influencing another.
5. Do not silently modify AI-generated code before recording the original version.
6. Compile or execute each implementation using the stated environment.
7. Record actual errors, corrections, and test outcomes.
8. Ask the AI to review or improve the code, but independently verify every suggested change.
9. Write a manual implementation using the same requirements and test data.
10. Compare the approaches using the same criteria.

## 8. Prompt Set — Persona-Based Programming

The following prompts are designed to be used with each selected AI tool. Replace the language name where indicated. Keep the application requirements unchanged so the tools can be compared fairly.

### Prompt 1 — Persona-Based Code Generation

**Persona:** Software developer

```text
Act as an experienced software developer who is comfortable writing
clean and beginner-friendly [Python / C / Java] programs.

I am building a small Student Performance Analyzer. It should accept
a student identifier and marks for five subjects. Each mark must be
between 0 and 100. The program should calculate the total and average,
assign a grade using the given grading scale, and show PASS only when
the student has scored at least 35 in every subject.

Grades:
A: 90 to 100
B: 80 to below 90
C: 70 to below 80
D: 60 to below 70
E: 50 to below 60
F: below 50

Please write a complete [language] program for this. Validate the
inputs, handle invalid values properly, and keep the code readable.
Use standard language features and explain how to compile or run it.
Also explain any assumptions you have made. dont skip the case where
the average is good but one subject mark is below 35.
```

**Purpose:** Generate the first implementation using a clear programming persona and a fixed functional specification.

### Prompt 2 — Persona-Based Code Review

**Persona:** Senior code reviewer

```text
Act as a senior software engineer reviewing code written by a student.

I have a [Python / C / Java] implementation of the Student Performance
Analyzer. I will paste the complete code below.

Please review it against the requirements:
- Five subject marks must be accepted.
- Marks outside 0 to 100 must be rejected.
- Total and average must be calculated correctly.
- PASS requires at least 35 in every subject.
- The grade must follow the specified average-based scale.
- Invalid input must not produce a misleading report.

Identify syntax issues, runtime problems, logical bugs, weak input
validation, confusing code, and any requirement that is missing.
For each issue, show where it occurs and explain why it matters.
Please dont rewrite the whole program immediately; first give me
the review findings.

Code:
[Paste the generated code here]
```

**Purpose:** Identify defects before requesting a rewrite, making the review process easier to understand and document.

### Prompt 3 — Persona-Based Debugging

**Persona:** Debugging engineer

```text
Act as a debugging engineer who helps developers find the actual
cause of a program failure instead of just changing code randomly.

Here is my [Python / C / Java] Student Performance Analyzer code,
along with the error or unexpected behaviour.

Expected behaviour:
[Describe what should happen]

Actual behaviour:
[Paste the error message or describe what happened]

Input used:
[Paste the exact input]

Please trace the issue, identify the root cause, and suggest the
smallest reliable fix. Explain why the original code failed and
provide the corrected code section. Also mention whether the fix
could affect any other part of the program. If you are unsure about
the cause, tell me what additional information is needed.

Code:
[Paste code here]
```

**Purpose:** Test whether a debugging persona can explain root causes and propose focused corrections.

### Prompt 4 — Persona-Based Code Optimization

**Persona:** Performance-focused software engineer

```text
Act as a software engineer who reviews code for efficiency without
making it unnecessarily complicated.

Review this [Python / C / Java] Student Performance Analyzer.
It processes five subject marks for one student.

Check for repeated calculations, unnecessary operations, confusing
conditions, avoidable memory use, and opportunities to improve
readability. Suggest only changes that provide a real benefit for
this small program.

Show:
1. The current approach.
2. The proposed improvement.
3. Why the change is useful.
4. Whether the output and behaviour remain the same.
5. The time and space complexity before and after, where a meaningful
   difference exists.

Please preserve all validation and grading rules. Dont sacrifice
correctness just to make the code shorter.

Code:
[Paste code here]
```

**Purpose:** Evaluate whether AI can improve implementation quality while preserving the specified behaviour.

### Prompt 5 — Persona-Based Complexity Analysis

**Persona:** Algorithms and data-structures instructor

```text
Act as an algorithms instructor explaining complexity to a student
who is learning to analyse programs.

Analyse this [Python / C / Java] Student Performance Analyzer.
Explain the time complexity and auxiliary space complexity of the
main operations, including input validation, total calculation,
average calculation, grade selection, and report generation.

State what input size variable you are using. Explain whether the
complexity changes if the number of subjects grows from 5 to n.
Avoid giving a complexity label without explaining where it comes
from. If an operation depends on the programming language or
runtime, mention that distinction.

Code:
[Paste code here]
```

**Purpose:** Assess the correctness and educational value of AI-generated complexity explanations.

### Prompt 6 — Persona-Based Unit Test Generation

**Persona:** Software test engineer

```text
Act as a software test engineer responsible for checking a student
project before it is submitted.

Generate unit tests for my [Python / C / Java] Student Performance
Analyzer. Cover normal cases, boundary values, invalid marks,
non-numeric input, and the important rule that a student fails if
even one subject is below 35.

For every test, include:
- Test case name
- Input
- Expected result
- Requirement being checked

Use a testing approach suitable for [language]. Keep the tests
independent and repeatable. Include edge cases that a beginner may
miss. Do not claim the tests have passed; I will run them locally.

Code:
[Paste code here]
```

**Purpose:** Evaluate the AI tool's ability to produce meaningful tests, especially for boundary conditions and logical rules.

### Prompt 7 — Persona-Based Cross-Language Comparison

**Persona:** Software architect

```text
Act as a software architect comparing implementations of the same
small application in different programming languages.

I have implemented the Student Performance Analyzer in Python, C,
and Java. All three versions are intended to follow the same
requirements and test cases.

Compare the code for correctness, readability, input handling,
error handling, modularity, maintainability, memory management,
testing support, portability, and ease of debugging.

Do not declare one language the winner just because it uses fewer
lines. Point out differences caused by the language itself and
separate those from differences in the way the code was written.
Use a comparison table and mention any behaviour that is not
consistent across the three implementations.

Python:
[Paste code]

C:
[Paste code]

Java:
[Paste code]
```

**Purpose:** Compare language-specific implementation trade-offs while keeping the application requirements consistent.

## 9. Code Generation and Execution Record

Complete this section after using the AI tools. Save each generated source file separately.

| Language | AI Tool | Source file | Compiled / executed? | Actual outcome |
|---|---|---|---|---|
| Python | [Tool] | [filename.py] | [Yes/No] | [Record result] |
| C | [Tool] | [filename.c] | [Yes/No] | [Record result] |
| Java | [Tool] | [filename.java] | [Yes/No] | [Record result] |

If you use multiple AI tools for each language, add a separate row for every generated implementation.

### 9.1 Execution Evidence

For each implementation, preserve:

- The original AI-generated code.
- The exact input used.
- The actual output or error message.
- The compiler/interpreter and version.
- Any corrections made after the first run.
- The final tested source code.

Do not replace an error screenshot or failed run with a corrected output without documenting the debugging step.

## 10. Bug Identification and Debugging

Classify issues using the following categories:

| Bug category | Meaning | Example to check in this experiment |
|---|---|---|
| Syntax error | Code violates language grammar | Missing delimiter, incorrect declaration |
| Compile-time error | Compiler cannot produce an executable program | Type mismatch or undeclared identifier |
| Runtime error | Failure occurs while the program is running | Invalid conversion or unsafe input handling |
| Logical error | Program runs but produces the wrong result | PASS despite a subject mark below 35 |
| Validation error | Invalid input is accepted or handled incorrectly | Accepting a mark of 101 |
| Design / maintainability issue | Code is difficult to extend or understand | Repeated logic or tightly coupled operations |

### 10.1 Bug Tracking Table

| Bug ID | Language | AI tool | Input / condition | Observed issue | Root cause | Fix applied | Retest outcome |
|---|---|---|---|---|---|---|---|
| B1 | [Language] | [Tool] | [Input] | [Actual issue] | [Cause] | [Fix] | [Actual result] |
| B2 | [Language] | [Tool] | [Input] | [Actual issue] | [Cause] | [Fix] | [Actual result] |
| B3 | [Language] | [Tool] | [Input] | [Actual issue] | [Cause] | [Fix] | [Actual result] |

If no bugs are found in a particular implementation, record that it passed the tests you actually performed. Do not invent defects merely to fill the table.

## 11. Code Optimization

Optimization should preserve correctness. For this small application, readability and reliable input validation may matter more than micro-optimizations.

Review the following areas:

1. Avoid calculating the same total or average repeatedly.
2. Use a clear loop or equivalent construct to process subject marks.
3. Keep grade selection understandable and ensure boundary values are handled correctly.
4. Separate input, validation, calculation, and display responsibilities where appropriate.
5. Avoid unnecessary global variables and duplicated code.
6. Use safe and idiomatic input handling for each language.
7. Do not introduce complex data structures when a simple array or list is sufficient.

### 11.1 Before-and-After Record

| Aspect | Original implementation | Optimized implementation | Reason for change |
|---|---|---|---|
| Repeated calculations | [Observation] | [Change] | [Reason] |
| Input validation | [Observation] | [Change] | [Reason] |
| Code structure | [Observation] | [Change] | [Reason] |
| Memory usage | [Observation] | [Change] | [Reason] |
| Readability | [Observation] | [Change] | [Reason] |
| Correctness after change | [Test evidence] | [Test evidence] | [Conclusion] |

## 12. Time and Space Complexity

Let **n** represent the number of subjects. In the selected example, n = 5.

For a straightforward implementation that reads and validates each mark once, calculates the total in one pass, calculates the average, and selects a grade using a fixed number of conditions:

| Operation | Time complexity | Explanation |
|---|---|---|
| Read and validate marks | O(n) | Each subject mark is processed once |
| Calculate total | O(n) | One pass over the marks |
| Calculate average | O(1) | A fixed number of arithmetic operations after total is known |
| Select grade | O(1) | A fixed number of comparisons |
| Display report | O(n) | If each subject mark is displayed |
| Overall | O(n) | Linear work is dominated by processing and displaying the n marks |

**Auxiliary space:** O(1) if the implementation stores only a fixed number of values or uses a fixed-size set of variables. If it stores all n marks in an array/list, the total storage for the marks is O(n), while the additional working space may still be O(1).

The exact analysis should be adjusted to match the submitted code. For the fixed five-subject version, the number of operations is bounded by a small constant; expressing it as O(n) explains how it scales if the number of subjects is generalized.

## 13. Unit Testing

Use the same functional test cases for Python, C, and Java. Adapt the test framework to each language, but do not change the expected behaviour.

### 13.1 Test Case Design

| Test ID | Input / condition | Expected behaviour |
|---|---|---|
| UT01 | All marks are 90 | Valid report, PASS, grade A |
| UT02 | Marks are 75, 68, 81, 70, 79 | Valid report and correct average-based grade |
| UT03 | One mark is exactly 35 and all others are valid | The subject meets the pass threshold |
| UT04 | One mark is 34 and the rest are high | Overall result must be FAIL |
| UT05 | All marks are 0 | Valid input, FAIL, grade F |
| UT06 | All marks are 100 | Valid input, PASS, grade A |
| UT07 | A mark is -1 | Reject input |
| UT08 | A mark is 101 | Reject input |
| UT09 | A mark is non-numeric | Reject input safely |
| UT10 | Missing or incomplete input | Handle according to the chosen input design without a misleading report |

### 13.2 Test Execution Results

| Test ID | Python result | C result | Java result | Evidence / notes |
|---|---|---|---|---|
| UT01 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT02 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT03 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT04 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT05 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT06 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT07 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT08 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT09 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |
| UT10 | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Pass/Fail/Not run] | [Notes] |

## 14. Manual Coding vs AI-Assisted Coding

To make this comparison fair, write a manual implementation using the same requirements, language, and test cases. Record the time spent and difficulties encountered. Do not compare an untested AI-generated program with a fully tested manual program without acknowledging the difference.

### 14.1 Comparison Parameters

| Parameter | Manual coding | AI-assisted coding |
|---|---|---|
| 1. Initial development time | [Record actual time] | [Record actual time] |
| 2. Requirement understanding | [Observation] | [Observation] |
| 3. Code correctness | [Test evidence] | [Test evidence] |
| 4. Readability | [Observation] | [Observation] |
| 5. Debugging effort | [Record effort] | [Record effort] |
| 6. Input validation quality | [Observation] | [Observation] |
| 7. Optimization quality | [Observation] | [Observation] |
| 8. Unit test coverage | [Actual tests] | [Actual tests] |
| 9. Maintainability | [Observation] | [Observation] |
| 10. Learning and understanding | [Reflection] | [Reflection] |

### 14.2 Discussion Points

- Did AI reduce the time needed to create the first version?
- How much time was later spent understanding, correcting, and testing the generated code?
- Did the AI tool explain why its implementation worked?
- Were there any bugs that were difficult to notice from reading the code alone?
- Did manual coding help the student understand the logic more deeply?
- Was the final result better when AI suggestions were reviewed and combined with the student's own understanding?

## 15. Multiple AI Tool Comparison

Use the following table to compare the actual tools tested. Keep the same programming task and prompts wherever possible.

| Comparison parameter | AI Tool 1 | AI Tool 2 | AI Tool 3 (optional) |
|---|---|---|---|
| 1. Code generation quality | [Observation] | [Observation] | [Observation] |
| 2. Correctness on first run | [Evidence] | [Evidence] | [Evidence] |
| 3. Language support | [Observation] | [Observation] | [Observation] |
| 4. Debugging explanation | [Observation] | [Observation] | [Observation] |
| 5. Quality of code optimization | [Observation] | [Observation] | [Observation] |
| 6. Complexity explanation | [Observation] | [Observation] | [Observation] |
| 7. Unit test usefulness | [Observation] | [Observation] | [Observation] |
| 8. Requirement adherence | [Observation] | [Observation] | [Observation] |
| 9. Clarity of explanations | [Observation] | [Observation] | [Observation] |
| 10. Overall usefulness | [Observation] | [Observation] | [Observation] |

## 16. Code Quality Evaluation

Score each implementation using evidence from the source code and test results.

| Criterion | What to inspect | Weight |
|---|---|---:|
| Functional correctness | Meets all stated requirements | 20% |
| Input validation and robustness | Handles invalid and boundary input safely | 15% |
| Readability | Clear names, formatting, and understandable logic | 10% |
| Modularity | Responsibilities are separated appropriately | 10% |
| Error handling | Failures are handled without misleading output | 10% |
| Efficiency | Avoids unnecessary operations and resource use | 10% |
| Testability | Logic can be tested reliably | 10% |
| Maintainability | Reasonably easy to modify or extend | 10% |
| Documentation | Useful comments and instructions | 5% |
| **Total** | | **100%** |

Use a score from 1 to 5 for each criterion:

- 1 — Poor
- 2 — Needs significant improvement
- 3 — Acceptable
- 4 — Good
- 5 — Excellent

**Weighted score formula:**

`Weighted Score = Σ (Criterion Score ÷ 5) × Criterion Weight`

Calculate the score separately for each implementation. A high score must be supported by actual code inspection and test evidence.

### 16.1 Code Quality Score Record

| Implementation | Correctness | Validation | Readability | Modularity | Error handling | Efficiency | Testability | Maintainability | Documentation | Total / 100 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Python — AI-assisted | — | — | — | — | — | — | — | — | — | Pending |
| C — AI-assisted | — | — | — | — | — | — | — | — | — | Pending |
| Java — AI-assisted | — | — | — | — | — | — | — | — | — | Pending |
| Manual implementation | — | — | — | — | — | — | — | — | — | Pending |

## 17. Analysis and Discussion

After completing the implementation and testing, discuss the following:

1. Which AI tool generated the most useful initial code, and what evidence supports the observation?
2. Did the persona pattern improve the response compared with a simple request?
3. Which language required the most debugging, and was the difficulty caused by the language, the prompt, or the generated code?
4. What types of bugs appeared most often?
5. Did AI-generated fixes solve the root causes or only the visible symptoms?
6. Were the optimization suggestions meaningful for this application's size?
7. Were the complexity explanations consistent with the actual implementations?
8. Did the generated unit tests cover important boundary and invalid-input cases?
9. How did manual coding compare with AI-assisted coding in time, understanding, and final code quality?
10. What tasks should a developer always verify instead of blindly trusting an AI tool?

Support the discussion with source-code examples, test records, and execution evidence.

## 18. Result

[Complete this section after generating, compiling/executing, debugging, and testing the programs.]

The experiment was conducted using [AI tool names] to develop a Student Performance Analyzer in Python, C, and Java. Persona-based prompts were used for code generation, code review, debugging, optimization, complexity analysis, and unit test generation.

The actual testing showed that [summarize verified results]. The main issues identified were [list actual bugs or state that no issues were found in the tests performed]. The comparison between manual and AI-assisted coding indicated that [summarize evidence-based comparison].

**Do not submit this section with placeholders.** Include only the tools used, programs executed, bugs observed, and results supported by your records.

## 19. Conclusion

This experiment explores how multiple AI tools can assist with practical programming tasks when guided through persona-based prompts. By using a consistent application in Python, C, and Java, the experiment provides a way to examine code generation, debugging, optimization, complexity analysis, and unit test creation across different programming languages.

AI assistance can help developers create an initial implementation, explore possible fixes, and generate test ideas. However, generated code may still contain logical errors, incomplete validation, or assumptions that do not match the requirements. Compilation, execution, testing, and independent review remain essential.

The comparison with manual coding helps show where AI assistance is useful and where the programmer's own understanding is necessary. The most reliable approach is to use AI as a development assistant while keeping technical decisions, verification, and responsibility with the developer.

## 20. Limitations

- AI tools may generate plausible-looking code that contains hidden logical errors.
- Different tools may use different models, versions, or settings, affecting fairness.
- A small application cannot represent every challenge found in large software projects.
- Time measurements may vary with network conditions and tool response times.
- Code quality scores can be subjective unless supported by clear evidence.
- AI-generated unit tests may repeat the same assumptions as the generated code and miss shared mistakes.
- Complexity explanations must be checked against the actual implementation and language runtime.

## 21. Future Enhancements

1. Repeat each prompt across multiple trials to check consistency.
2. Test a more complex application with files, APIs, or database operations.
3. Compare additional AI tools and record model/version details.
4. Use language-specific automated testing and static-analysis tools.
5. Measure execution time and memory use for larger input sizes.
6. Ask an independent reviewer to assess code quality and reduce scoring bias.
7. Compare AI-generated fixes with fixes independently written by a developer.

## 22. References

Add the resources actually used during the experiment. Possible sources include:

- Official Python documentation: https://docs.python.org/3/
- GCC documentation: https://gcc.gnu.org/onlinedocs/
- Java documentation: https://docs.oracle.com/en/java/
- Official documentation for each AI tool used.
- Documentation for the unit-testing or static-analysis frameworks used.

Cite any additional articles, tutorials, standards, or technical references consulted. Do not list a resource as consulted unless it was actually used.

## 23. Student Submission Checklist

- [ ] Date and registration number included.
- [ ] Application and requirements explained.
- [ ] More than one AI tool used and identified.
- [ ] Persona pattern explained and demonstrated.
- [ ] Python, C, and Java code generated and saved.
- [ ] Exact prompts and original AI responses recorded.
- [ ] Each program compiled or executed, with evidence.
- [ ] Bugs identified and debugging steps documented.
- [ ] Optimization suggestions reviewed and verified.
- [ ] Time and space complexity explained.
- [ ] Unit tests generated, executed, and results recorded.
- [ ] Manual implementation completed for a fair comparison.
- [ ] Multiple AI tools compared using actual evidence.
- [ ] Code quality analysis completed.
- [ ] Result and conclusion reflect the experiment actually performed.
- [ ] References and supporting evidence included.

---

**Experiment 06 — End of Report**
