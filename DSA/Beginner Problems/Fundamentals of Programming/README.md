# Beginner Problems: Fundamentals of Programming

This section summarizes the seven articles under **Beginners Problems → Fundamentals of Programming** in the [Striver A2Z DSA Sheet](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet).

The goal is not to memorize programming syntax. It is to understand how a computer works, how to express a problem as logic, and how to prove that an algorithm works before implementing it in a language.

---

## Article 1: Breaking the Myth

### DSA Is Language-Independent

> **DSA is about concepts, patterns, and problem-solving.** C++, Java, and Python are only different ways to express the solution.

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/breaking-the-myth-dsa-is-language-independent) · [Watch the video](https://youtu.be/qbwJ1U6I-IU)

### Logic Comes Before Syntax

Knowing keywords does not automatically tell you how to solve a problem. Knowing `if`, `else`, `for`, or `while` is equivalent to knowing words without necessarily knowing what to say.

```mermaid
flowchart LR
    A[Understand the problem] --> B[Design the logic]
    B --> C[Write pseudocode]
    C --> D[Translate it into a language]
    D --> E[C++ / Java / Python]
```

### Pseudocode Example

Check whether an integer is even or odd:

```text
READ N

IF N MOD 2 = 0
    DISPLAY "Even"
ELSE
    DISPLAY "Odd"
END IF
```

- `MOD` calculates the remainder.
- `8 MOD 2 = 0`, so 8 is even.
- `7 MOD 2 = 1`, so 7 is odd.

### Summary Diagram

![Logic and Language](https://static.takeuforward.org/content/dsa-is-language-independent-images/01-logic-and-language.png)

### Key Takeaway

Learn to reason about the problem independently of C++, Java, or Python. Once the logic is clear, translating it into a programming language becomes mechanical.

---

## Article 2: Programming and What Are Computers?

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/programming-and-computers) · [Watch the video](https://youtu.be/y_tiNJXgA2U)

### 1. A Program Is Ordered Instructions

A **program** is a sequence of precise instructions for a computer to carry out a task.

Think of a recipe:

1. Wash the rice.
2. Add a specified amount of water.
3. Heat the rice and water.
4. Wait until it is cooked.
5. Serve it.

Changing the order can produce a completely different result. The steps must be in the correct sequence, and missing details must be stated explicitly.

![Ordered instructions: cooking rice](https://static.takeuforward.org/content/programming-and-computers-images/01-ordered-instructions.png)

### 2. A Computer Follows Instructions

A computer combines:

- **Speed:** it executes many instructions quickly.
- **Obedience:** it follows instructions literally.

It does not have human common sense or automatically understand the programmer's intention. Therefore, the programmer must describe valid inputs, decisions, output, and edge cases precisely.

### 3. Hardware and Software

| Term | Meaning | Examples |
| :--- | :--- | :--- |
| **Hardware** | Physical components | CPU, RAM, storage, screen, keyboard |
| **Software** | Programs and related data | Operating system, browser, calculator, app |

![Hardware and software](https://static.takeuforward.org/content/programming-and-computers-images/02-hardware-and-software.png)

### 4. CPU, RAM, and Storage

- **Storage** permanently saves files, applications, photos, and videos.
- **RAM** provides fast, temporary working memory for currently active programs.
- **CPU** executes instructions and performs calculations and comparisons.
- **Operating system** coordinates hardware, memory, applications, and file access.

![RAM and caching](https://static.takeuforward.org/content/programming-and-computers-images/03-ram-and-caching.png)

### Study-Table Model

```mermaid
flowchart LR
    A[Storage: bookshelf] -->|Load needed files| B[RAM: study table]
    B --> C[CPU: student's brain]
    C --> D[Execute calculations and decisions]
    D --> E[Display the result]
```

![CPU, RAM and storage: study-table model](https://static.takeuforward.org/content/programming-and-computers-images/04-cpu-ram-storage.png)

### 5. Programs, Bugs, and Debugging

- **Programming:** the activity of creating instructions.
- **Program:** the resulting set of instructions.
- **Bug:** a defect that produces wrong or unexpected behaviour.
- **Debugging:** reproducing a defect, locating its cause, fixing it, and testing the fix.

![Debugging process](https://static.takeuforward.org/content/programming-and-computers-images/06-debugging-process.png)

### 6. Why Programming Languages Exist

Writing directly in binary is impractical. Programming languages provide a readable, formal way to express instructions. C++, Java, Python, and other languages transform human-readable instructions into executable work through compilers, interpreters, runtimes, or virtual machines.

### Key Takeaway

An executable program is a precise sequence of instructions running on hardware, with data moving between storage, RAM, and the CPU.

---

## Article 3: How to Think Like a Programmer

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/how-to-think-like-a-programmer) · [Watch the video](https://youtu.be/iv7jtDODKrg)

### 1. From Requirement to Working Code

The fundamental workflow is:

```mermaid
flowchart LR
    A[Read the requirement] --> B[Identify input and output]
    B --> C[Build a model]
    C --> D[Design an algorithm]
    D --> E[Test ordinary and edge cases]
    E --> F[Write code]
```

![From understanding to working code](https://static.takeuforward.org/content/images/01-requirement-to-code.png)

### 2. Read the Problem as a Contract

A problem specification defines:

| Part | Question |
| :--- | :--- |
| **Input** | What information is given? |
| **Output** | What must be produced? |
| **Rules** | How are inputs transformed into output? |
| **Constraints** | Which values are allowed or prohibited? |
| **Edge cases** | Which boundaries or special states need testing? |

![Input, output, rules, constraints and edge cases](https://static.takeuforward.org/content/images/03-five-part-problem-contract.png)

### Worked Example: Comparing Two Numbers

For input `a` and `b`, output the larger number, or `"Equal"` when they are equal.

```text
READ a, b

IF a > b
    DISPLAY a
ELSE IF b > a
    DISPLAY b
ELSE
    DISPLAY "Equal"
END IF
```

The same logic handles every relationship:

| Inputs | Result |
| :--- | :--- |
| `8, 13` | `13` |
| `100, -4` | `100` |
| `7, 7` | `Equal` |

![Comparing two numbers, including equality](https://static.takeuforward.org/content/images/02-two-numbers-and-equality.png)

### 3. The Four Computational Thinking Skills

![The four skills of computational thinking](https://static.takeuforward.org/content/images/05-four-thinking-skills.png)

1. **Decomposition:** break a large task into smaller responsibilities.
2. **Pattern recognition:** identify reusable logical structures.
3. **Abstraction:** keep relevant details and hide irrelevant or lower-level implementation details.
4. **Algorithmic thinking:** arrange the steps and decisions in a valid order.

### 4. Decomposition Example

A food-delivery application can be divided into:

- Accounts
- Restaurant search
- Menus
- Cart
- Pricing
- Payment
- Restaurant confirmation
- Delivery
- Tracking

Each responsibility can be divided into smaller tasks. Solving “build the entire application” at once is usually less effective than solving these responsibilities independently and combining them correctly.

![Breaking a food-delivery application into smaller responsibilities](https://static.takeuforward.org/content/images/06-food-app-decomposition.png)

### Key Takeaway

Do not begin with code. Begin with a clear requirement, a precise model, and an algorithm whose ordinary cases and edge cases have been tested.

---

## Article 4: Flowcharts and Pseudocode

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/flowcharts-and-pseudocode) · [Watch the video](https://youtu.be/ynlGEO4bhiI)

### Planning Ladder

```mermaid
flowchart LR
    A[Problem] --> B[Algorithm]
    B --> C[Flowchart]
    C --> D[Pseudocode]
    D --> E[Program]
```

A **flowchart** makes control flow visible. **Pseudocode** expresses the same logic with structured, language-independent instructions.

### Flowchart Symbols

![Flowchart legend](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/01-flowchart-symbols.png)

| Shape | Purpose |
| :--- | :--- |
| Oval / rounded rectangle | Start or End |
| Parallelogram | Input or output |
| Rectangle | Process or calculation |
| Diamond | Condition or decision |
| Arrow | Direction of control flow |
| Connector | Join separated chart sections |

### Three Basic Control Structures

#### Sequence

Steps execute one after another.

```text
READ length
READ width
SET area = length × width
DISPLAY area
```

![Area sequence](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/02-sequence-area.png)

#### Selection

A condition chooses a path.

```mermaid
flowchart TD
    A[Read age] --> B{age >= 18?}
    B -->|Yes| C[Display Eligible]
    B -->|No| D[Display Not Eligible]
    C --> E[End]
    D --> E
```

![Age selection](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/03-selection-age.png)

#### Iteration

A loop repeats while a stopping condition remains true.

```text
READ N
SET i = 1

WHILE i <= N
    DISPLAY i
    SET i = i + 1
END WHILE
```

![Print 1 to N loop](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/04-loop-print-n.png)

For `N = 3`, the loop prints `1 2 3`. It checks `i <= N` four times, including the final stopping check.

### Common Loop Failures

- Forgetting initialization.
- Testing `i < N` instead of `i <= N`.
- Forgetting `i = i + 1`.
- Resetting the loop variable during every repetition.
- Displaying intermediate values instead of the final result.

### Selection Inside Iteration

```mermaid
flowchart TD
    A[Read N] --> B[Initialize i = 1]
    B --> C{i <= N?}
    C -->|Yes| D[Read current marks]
    D --> E{marks >= 40?}
    E -->|Yes| F[Display Pass]
    E -->|No| G[Display Fail]
    F --> H[Update i]
    G --> H
    H --> C
    C -->|No| I[End]
```

![Pass/Fail decision inside a loop](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/05-decision-inside-loop.png)

### ATM Example

The article separates authentication and withdrawal into two diagrams:

1. Allow at most three incorrect PIN attempts.
2. Authenticate the PIN.
3. Read the withdrawal amount.
4. Validate positive amount, account balance, and ATM cash.
5. Only then authorize, dispense, and update the balance.

![ATM authentication](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/06-atm-authentication.png)

![ATM transaction](https://static.takeuforward.org/content/flowcharts-and-pseudocode-images/07-atm-withdrawal.png)

### Pseudocode

```text
READ age

IF age >= 18 THEN
    DISPLAY "Eligible"
ELSE
    DISPLAY "Not eligible"
END IF
```

Pseudocode has no universal grammar. Its purpose is to make the algorithm precise enough to implement consistently.

### Key Takeaway

Use flowcharts to see decisions and repetition, then express the same process as pseudocode before introducing language syntax.

---

## Article 5: Flowchart Problem-Solving

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/flowchart-problem-solving) · [Watch the video](https://youtu.be/usbMw83zi4c)

### Repeated Problem-Solving Cycle

```mermaid
flowchart LR
    A[Understand] --> B[Model]
    B --> C[Draw]
    C --> D[Dry-run]
    D --> E[Challenge]
    E --> F[Express as pseudocode]
```

Before drawing, answer:

1. What is required?
2. What are the inputs?
3. What output is expected?
4. What calculations are needed?
5. What conditions create branches?
6. What repeats?
7. Which boundaries or invalid cases must be considered?

### Major Worked Examples

#### Student Results

Validate marks in the `0–100` range, calculate the average, and pass only if every subject has at least 40 marks.

![Three-subject result](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/01-three-subject-result.png)

#### Largest of Three Numbers

The champion approach keeps the greatest value seen so far:

```text
SET largest = a

IF b > largest
    SET largest = b
END IF

IF c > largest
    SET largest = c
END IF

DISPLAY largest
```

This pattern extends naturally from three values to `N` values.

![Current champion](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/03-current-champion.png)

#### Grade Classification

Chained conditions must run from the highest grade threshold to the lowest. Inserting a low threshold first can incorrectly classify a high mark.

| Mark | Grade |
| :--- | :--- |
| 90–100 | A |
| 75–89 | B |
| 60–74 | C |
| 40–59 | D |
| 0–39 | F |

![Grade classification](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/04-grade-classification.png)

#### Sum from 1 to N

Four loop questions:

1. Starting state: `sum = 0`, `i = 1`
2. Continue while: `i <= N`
3. Repeated work: `sum = sum + i`
4. Progress: `i = i + 1`

![Sum to N](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/05-sum-to-n.png)

#### Sum of Digits

For `472`:

- `472 MOD 10 = 2`
- `472 DIV 10 = 47`
- Repeat with `47`, then `4`.
- Final digit sum is `13`.

![Sum of digits](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/06-sum-of-digits.png)

#### Restaurant Bill

Sequence only: add both item prices and the delivery fee.

#### Free Delivery

Delivery costs ₹40 below ₹499. Exactly ₹499 receives free delivery.

![Free delivery boundary](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/08-free-delivery.png)

#### Electricity Slab Billing

Slabs must be priced separately:

```text
First 100 units  → ₹2 per unit
Next 100 units   → ₹3 per unit
Units above 200  → ₹5 per unit
```

For 250 units:

- `100 × 2 = 200`
- `100 × 3 = 300`
- `50 × 5 = 250`
- Total = ₹750

Do not multiply all units by the final slab's rate.

![Slab billing](https://static.takeuforward.org/content/flowchart-problem-solving-lab-images/09-slab-billing.png)

### Key Takeaway

The best flowchart follows the stated contract exactly. Boundary values, invalid values, and “new assumptions” must not be silently added or ignored.

---

## Article 6: Dry Runs, Edge Cases and Debugging

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/dry-runs-edge-cases-and-debugging) · [Watch the video](https://youtu.be/Chf3JhFO4nU)

### 1. What a Dry Run Does

A **dry run** manually executes an algorithm while recording:

- The next instruction.
- Current variable values.
- Condition results.
- Selected branches.
- Loop progress.
- Final output.

### 2. Trace Tables

For digit sum of `472`:

| Iteration | `N` before | `digit` | `sum` before | `sum` after | `N` after |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 472 | 2 | 0 | 2 | 47 |
| 2 | 47 | 7 | 2 | 9 | 4 |
| 3 | 4 | 4 | 9 | 13 | 0 |

![First divergence](https://static.takeuforward.org/content/images/01-first-divergence.png)

A trace table reveals the first wrong state instead of only showing the final wrong answer.

### 3. Three Error Families

| Error | When it occurs | Example |
| :--- | :--- | :--- |
| **Syntax** | Source violates language grammar | Missing bracket or semicolon |
| **Runtime** | Execution reaches an impossible operation | Division by zero or invalid access |
| **Logical** | Program runs but gives the wrong result | `>` used instead of `>=` |

![Error families](https://static.takeuforward.org/content/images/02-error-families.png)

### 4. Factorial Bug Example

The faulty initialization `answer = 0` destroys every product:

```text
0 × 1 = 0
0 × 2 = 0
0 × 3 = 0
0 × 4 = 0
```

The correct multiplicative identity is `answer = 1`.

![Factorial initialization](https://static.takeuforward.org/content/images/03-factorial-initialization.png)

### 5. Edge Cases and Invalid Inputs

| Category | Meaning | Example |
| :--- | :--- | :--- |
| Typical case | Normal valid input | Age 25 |
| Edge case | Valid boundary or special case | Age exactly 18 |
| Invalid input | Outside the stated contract | Negative age if invalid |
| Exceptional situation | External disruption | Network failure during payment |

![Test categories](https://static.takeuforward.org/content/images/04-test-categories.png)

### 6. Deliberate Test Design

For a threshold of `marks >= 40`, test:

- `39`: just below
- `40`: exactly on the boundary
- `41`: just above

Useful test categories include:

- Typical input
- Equality or duplicate values
- Zero
- Negative values, when allowed
- Smallest meaningful input
- Invalid input
- Every feasible branch

### 7. Debugging Workflow

```mermaid
flowchart TD
    A[Reproduce the failure] --> B[Write expected result]
    B --> C[Reduce to smallest failing input]
    C --> D[Trace relevant state]
    D --> E[Find first divergence]
    E --> F[Explain the root cause]
    F --> G[Make smallest correct fix]
    G --> H[Retest failure, success, and edge cases]
```

![Debugging workflow](https://static.takeuforward.org/content/images/05-debugging-workflow.png)

### 8. Invariants

An **invariant** is a truth that remains meaningful throughout a repeated process.

Examples:

- In a current-champion loop, `largest` holds the greatest value seen so far.
- In sum-to-N, `sum` holds the total of values already processed.

An invariant helps explain why intermediate state is correct and why stopping the process produces the final answer.

![Invariants](https://static.takeuforward.org/content/images/07-invariants.png)

### Key Takeaway

Debugging is systematic: find the earliest mismatch, explain the root cause, change only the responsible logic, and test the original failure plus nearby cases.

---

## Article 7: Programming Languages and Choosing a Path

[Read the article](https://takeuforward.org/blogs/data-structure-and-algorithm/programming-languages-and-choosing-a-path) · [Watch the video](https://youtu.be/qY_PY3o-pd4)

### 1. What a Language Provides

A programming language combines:

- **Vocabulary:** keywords and names.
- **Syntax:** the allowed arrangement of symbols.
- **Semantics:** the meaning of valid statements.
- **Data representation:** numbers, text, booleans, and collections.
- **Control flow:** sequence, decisions, repetition, and functions.
- **Abstraction:** reusable named components.

![Syntax, semantics and correctness](https://static.takeuforward.org/content/programming-languages-and-choosing-a-path-images/01-syntax-semantics-correctness.png)

Changing `>=` to `>` may still be syntactically valid but produce an incorrect age boundary. Syntax, semantics, and correctness are separate concerns.

### 2. Abstraction Ladder

![Abstraction ladder](https://static.takeuforward.org/content/programming-languages-and-choosing-a-path-images/02-abstraction-ladder.png)

Abstraction allows a program to be written as `total = price + tax` while the lower layers handle memory locations, machine instructions, CPU registers, and operating-system services.

### 3. What Happens After Pressing Run

```mermaid
flowchart LR
    A[Source code] --> B[Editor or IDE]
    B --> C[Compiler or interpreter]
    C --> D[Executable or runtime representation]
    D --> E[Operating system creates a process]
    E --> F[CPU executes instructions]
    F --> G[Input, computation, and output]
```

The exact execution process differs by language and implementation:

| Language | Common execution path |
| :--- | :--- |
| **C++** | Compile → link → executable → operating-system process |
| **Python** | Source → bytecode → interpreter/runtime |
| **Java** | Source → bytecode → JVM → interpreter/JIT compilation |

![Execution paths](https://static.takeuforward.org/content/programming-languages-and-choosing-a-path-images/03-execution-paths.png)

Tools have separate roles:

- Editor: writes source.
- IDE: combines editing, running, project, and debugging tools.
- Compiler: translates source and reports detected errors.
- Interpreter: executes source or an intermediate representation.
- Runtime: provides services and an execution environment.
- Terminal: starts tools and programs.

### 4. Language Ecosystem

Languages differ through:

- Performance and memory control
- Static or dynamic typing
- Libraries and frameworks
- Build and debugging tools
- Community and documentation
- Existing company and platform codebases

![Language ecosystem](https://static.takeuforward.org/content/programming-languages-and-choosing-a-path-images/04-language-ecosystem.png)

### 5. Choosing C++, Java, or Python

| Language | Choose it when |
| :--- | :--- |
| **C++** | DSA/competitive programming is central or college uses C/C++ |
| **Java** | Backend/enterprise development, Android, or explicit static structure fits |
| **Python** | Readability, automation, data science, AI, or fast initial learning is preferred |

All three are valid starting points for DSA.

![Choose a language](https://static.takeuforward.org/content/programming-languages-and-choosing-a-path-images/05-choose-a-language.png)

### Practical Selection Rules

- Follow the language used in your course or by a mentor.
- Check placement or work requirements.
- Choose one language and stay consistent.
- Learn only the syntax needed to express algorithms.
- Practice the same logic in C++, Java, and Python when useful.
- Do not repeatedly switch languages for small reasons.

### Key Takeaway

A programming language is an implementation choice. A strong programmer learns the algorithm once and develops enough fluency to translate it into the chosen language.

---

## Final Fundamentals Checklist

```mermaid
flowchart TD
    A[Understand how computers execute instructions] --> B[Read the problem contract]
    B --> C[Model inputs and outputs]
    C --> D[Use decomposition and pattern recognition]
    D --> E[Draw flowcharts]
    E --> F[Write pseudocode]
    F --> G[Dry-run normal and edge cases]
    G --> H[Implement in one language]
    H --> I[Trace, debug, and retest]
```

- [ ] I can explain the difference between hardware and software.
- [ ] I can distinguish input, output, rules, constraints, and edge cases.
- [ ] I can design a sequence, decision, loop, and nested loop.
- [ ] I can draw and read basic flowchart symbols.
- [ ] I can write clear pseudocode.
- [ ] I can manually dry-run an algorithm.
- [ ] I can identify syntax, runtime, and logical errors.
- [ ] I can explain why a loop or invariant is correct.
- [ ] I can implement the same algorithm in one chosen language.
