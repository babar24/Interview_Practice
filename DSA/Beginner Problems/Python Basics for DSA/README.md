# Python Basics for DSA

This guide summarizes the Python beginner article linked from **Learn Python** in the [Striver A2Z DSA Sheet](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet?open=1995%2C2015). It highlights the Python fundamentals that help you read, write, and test solutions to data-structure and algorithm problems.

> **Source article:** [Python Tutorial for Beginners: Learn Python with Examples](https://takeuforward.org/blogs/programming-languages/python-tutorial-for-beginners?source=strivers-a2z-dsa-sheet)

## 1. Running Python

Python source files usually use the `.py` extension. CPython, the common Python implementation, compiles source to bytecode and runs it through its runtime.

| Tool | Purpose |
| :--- | :--- |
| Python interpreter | Runs Python code |
| Editor or IDE | Used to write and organize code |
| Terminal | Starts Python or runs a script |

For example, save this as `main.py`:

```python
print("Hello, Python!")
```

Run it from a terminal:

```text
python3 main.py
```

Interactive mode is useful for quick experiments; script mode is useful for saved, repeatable programs. A virtual environment can isolate a project's installed packages. The basic examples in the source article do not need extra packages.

## 2. Syntax, Comments, and Indentation

- Comments begin with `#` and continue to the end of the line.
- A colon (`:`) follows block headers such as `if`, `for`, `while`, `def`, and `class`.
- Indentation defines the statements belonging to a block. Use consistent indentation (commonly four spaces).
- Triple-quoted text is a string; when placed at the start of a module, class, or function, it can serve as a docstring.

```python
marks = 85

if marks >= 40:
    print("Pass")
else:
    print("Fail")
```

## 3. Variables, Types, Input, and Output

A variable name refers to a value. Python is dynamically typed, so a name does not need a type declaration before use.

| Type | Example | Represents |
| :--- | :--- | :--- |
| `int` | `85` | Whole numbers |
| `float` | `85.5` | Floating-point numbers |
| `str` | `"Asha"` | Text |
| `bool` | `True` | True/false values |
| `NoneType` | `None` | Absence of a value |

`input()` returns text. Convert it when a numeric value is needed:

```python
name = input()
marks = int(input())
print(name, marks)
```

Common conversions include `int("85")`, `float("85.5")`, and `str(85)`. A conversion can raise `ValueError` if the text is not in the expected format. `print()` displays values; it does not return a result to a caller.

## 4. Operators and Strings

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `+`, `-`, `*` | Arithmetic | `8 + 2` |
| `/` | Division | `9 / 2` gives `4.5` |
| `//` | Floor division | `9 // 2` gives `4` |
| `%` | Remainder | `9 % 2` gives `1` |
| `**` | Exponentiation | `2 ** 3` gives `8` |

Use parentheses to make calculation order clear. Floating-point values may have small representation and rounding differences.

Strings support indexing and slicing. Indexing starts at `0`; negative indexes count from the end. In a slice such as `text[1:4]`, the starting index is included and the stopping index is excluded.

```python
name = "Asha"
print(name[0])       # A
print(name[-1])      # a
print(name[1:3])     # sh
print(f"{name}: 85") # Asha: 85
```

Strings are immutable: string methods such as `.upper()` or `.replace()` produce a value rather than changing the original string. Other useful methods include `.lower()`, `.strip()`, `.find()`, and `.split()`.

## 5. Conditions and Boolean Logic

Comparison operators are `==`, `!=`, `<`, `>`, `<=`, and `>=`. Remember that `=` assigns a value while `==` compares values.

```python
if marks >= 90:
    grade = "A"
elif marks >= 75:
    grade = "B"
else:
    grade = "C"
```

Only the first matching branch runs. Order conditions carefully when ranges overlap.

- `and`: both conditions must be true.
- `or`: at least one condition must be true.
- `not`: reverses a condition's truth value.

Python supports chained comparisons such as `0 <= marks <= 100`. Conditions use truthiness: for example, `None`, `0`, and empty collections are false; non-empty strings are true. `and` and `or` short-circuit and may return one of their operands.

## 6. Core Collections

Collections group values and are especially useful in DSA problems.

| Collection | Example | Main property |
| :--- | :--- | :--- |
| List | `[85, 72, 91]` | Ordered and mutable |
| Tuple | `("Asha", 85)` | Ordered; positions cannot be reassigned |
| Set | `{85, 72, 91}` | Unique elements; no positional indexing |
| Dictionary | `{"name": "Asha", "marks": 85}` | Maps unique keys to values |

### Lists

Lists support indexing, slicing, and updates. Common operations include `append()` and `len()`.

```python
values = [4, 7, 4]
values.append(9)
print(values[0])       # 4
print(values[1:3])     # [7, 4]
print(len(values))     # 4
```

Assignment such as `backup = values` does not copy a list; both names refer to the same object. `values.copy()` creates a shallow copy, so nested mutable values may still be shared.

### Sets and Dictionaries

Sets remove duplicates and are useful for membership checks. Use `set()` to create an empty set; `{}` creates an empty dictionary.

Dictionaries store key-value pairs. Read a required key with `data[key]`; use `data.get(key, fallback)` when a fallback is appropriate. Reading a missing key with square brackets raises `KeyError`. Dictionary keys must be hashable: strings and integers are common keys, while lists cannot be keys.

## 7. Loops, Iterables, and Comprehensions

An iterable supplies values one at a time. Lists, strings, tuples, dictionaries, and `range` objects can be iterated over.

```python
for number in range(1, 4):
    print(number)  # 1, 2, 3
```

`range(start, stop, step)` includes the start and excludes the stop. A `while` loop repeats as long as its condition is true, so update its state toward a stopping condition to avoid an infinite loop.

| Statement | Effect |
| :--- | :--- |
| `break` | Exits the nearest enclosing loop |
| `continue` | Skips the rest of the current iteration |
| `pass` | Does nothing; acts as a placeholder |

A loop's `else` block runs after normal completion and is skipped if the loop exits with `break`. Nested loops run the inner loop for each iteration of the outer loop.

A list comprehension builds a new list from an iterable:

```python
marks = [85, 72, 91]
high_marks = [mark for mark in marks if mark >= 75]
```

This creates `[85, 91]` without changing `marks`.

## 8. Functions, Arguments, and Scope

Functions package reusable behavior. A function definition uses `def`; calling it runs its body. Parameters are names in the definition, and arguments are values supplied in the call.

```python
def has_passed(marks, pass_mark=40):
    return marks >= pass_mark

print(has_passed(85))  # True
```

- A **default argument** is used when the caller omits that argument.
- A **keyword argument** supplies a value by parameter name.
- `*args` gathers extra positional arguments into a tuple.
- `**kwargs` gathers extra keyword arguments into a dictionary.
- `return` sends a value back; `print()` only displays it.
- A function that reaches its end without `return` returns `None`.

Names assigned inside a function are generally local to it. A mutable object passed to a function can be changed through the parameter. Avoid mutable default arguments such as `items=[]`; use `None` and create a fresh list inside the function when needed.

## 9. Exceptions and Modules

Syntax errors prevent code from being parsed. Exceptions report problems during execution, such as converting unsuitable text to an integer.

```python
try:
    marks = int("eighty")
except ValueError:
    print("Marks must be a whole number.")
else:
    print(marks)
finally:
    print("Check complete.")
```

Handle specific exceptions where possible. Common examples include `NameError`, `TypeError`, `ValueError`, `IndexError`, `KeyError`, and `ZeroDivisionError`. A traceback helps locate where an exception occurred.

A module groups reusable Python code. The standard library provides modules without separate installation:

```python
from statistics import mean

print(mean([85, 72, 91]))
```

## 10. Reading and Writing Files

Files keep data after a program ends. `open()` returns a file object; `with` ensures it is closed when the block finishes.

```python
with open("student.txt", "w", encoding="utf-8") as file:
    file.write("Asha: 85\n")

with open("student.txt", "r", encoding="utf-8") as file:
    content = file.read()
```

Common modes:

- `"r"` reads an existing file.
- `"w"` writes and replaces existing contents.
- `"a"` appends to the end.

A relative path is resolved from the program's working directory. Specify an encoding, such as UTF-8, when working with text.

## 11. Object-Oriented Programming Basics

- A **class** defines a type of object.
- An **object** is an instance of a class.
- An **attribute** stores data on an object.
- A **method** defines behavior associated with a class.
- `__init__` initializes a new instance.
- `self` refers to the current instance in an instance method.

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def has_passed(self):
        return self.marks >= 40

student = Student("Asha", 85)
print(student.has_passed())  # True
```

Inheritance lets one class build on another; overriding lets a child class replace inherited method behavior.

## 12. Frequent Beginner Mistakes

| Mistake | Correct approach |
| :--- | :--- |
| Missing `:` after a block header | Add a colon after `if`, `for`, `while`, `def`, or `class` |
| Inconsistent indentation | Align statements belonging to the same block |
| Assuming `input()` returns a number | Convert its string result with `int()` or `float()` |
| Using `=` for comparison | Use `==` |
| Using `is` for ordinary value equality | Use `==`; reserve `is` for identity checks such as `x is None` |
| Expecting the stop of `range(1, 4)` to be included | Remember that the stop value is excluded |
| Treating list assignment as a copy | Use an appropriate copy operation when separate state is needed |
| Confusing `print()` and `return` | Printing displays; returning provides a value to the caller |

## 13. Small Practice Checks

1. Calculate the average of `85` and `72`.
2. Check whether `101` is within the inclusive range `0` to `100`.
3. Check whether `72` is even using `%`.
4. Write a function that returns the total of `[85, 72, 91]`.

<details>
<summary>Expected results</summary>

- `78.5`
- `False`
- `True`
- `248`

</details>

---

# Standard Libraries and Collections

This section summarizes **Python Libraries Part 1 and Part 2** from the **Standard Libraries & Collections** section of the [Striver A2Z DSA Sheet](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet?open=1193%2C1194). These tools help express common DSA operations with less code and make the intended data structure clear.

| Lesson | Sheet page | Blog |
| :--- | :--- | :--- |
| **Python Libraries Part 1** | [Open lesson](https://takeuforward.org/learning/dsa/python-libraries-part-1) | [Read the blog](https://takeuforward.org/blogs/data-structure-and-algorithm/programming-fundamentals/python-libraries-for-beginners-part-1) |
| **Python Libraries Part 2** | [Open lesson](https://takeuforward.org/learning/dsa/python-libraries-part-2) | [Read the blog](https://takeuforward.org/blogs/data-structure-and-algorithm/programming-fundamentals/python-libraries-for-beginners-part-2) |

## Python Libraries Part 1

### Built-in Functions and Iteration Helpers

Python's built-ins cover many everyday operations:

| Tool | Purpose |
| :--- | :--- |
| `len(values)` | Count items |
| `sorted(values, key=..., reverse=...)` | Return a newly sorted list without changing the input |
| `values.sort()` | Sort a list in place; returns `None` |
| `min()` / `max()` | Find the smallest or largest item, optionally using a `key` |
| `sum()` | Add values, optionally beginning from a supplied starting value |
| `any()` / `all()` | Check whether any or all values are truthy |
| `enumerate(values)` | Iterate over index-value pairs |
| `reversed(values)` | Iterate over a sequence in reverse |
| `range(start, stop, step)` | Generate integers; `stop` is excluded |

`key` lets a sort or min/max operation compare by a derived value, such as string length or absolute value. Python sorting is stable: items with equal keys keep their relative input order. Sorting `N` items takes `O(N log N)` time.

Use `values.count(item)` to count one particular value; use `collections.Counter` when you need a frequency table for many values.

### `collections` Data Structures

| Type | What it provides | Typical DSA use |
| :--- | :--- | :--- |
| `deque` | Fast additions and removals at either end; `append`, `appendleft`, `pop`, `popleft`, `rotate` | Queue, stack, and sliding-window processing |
| `Counter` | Dictionary-like frequency counts; `most_common()` | Frequency tables and top-frequency problems |
| `defaultdict` | Creates a default value when a missing key is accessed | Grouping values and building adjacency/frequency collections |
| `OrderedDict` | Dictionary with explicit order-management operations such as `move_to_end()` | LRU cache ordering |
| `namedtuple` | Tuple-like record with named fields | Fixed records such as points or pairs |

Deque operations at either end take `O(1)` time. A normal list is usually suitable for a stack using `append()` and `pop()` at its end; a deque is useful when both ends need efficient operations.

#### Frequency and Grouping Examples

```python
from collections import Counter, defaultdict

counts = Counter([1, 2, 2, 3, 3, 3])
print(counts[2])                 # 2
print(counts.most_common(1))     # [(3, 3)]

groups = defaultdict(list)
groups["A"].append("Mira")
groups["A"].append("Noah")
```

`defaultdict(list)` creates a fresh list for a new key; `defaultdict(int)` is useful for incrementing counts from zero. `Counter` is a specialized dictionary and returns zero for a missing count.

### Tuples, Named Tuples, and Custom Records

- A **tuple** stores an ordered, fixed sequence and supports unpacking: `x, y = point`.
- A **named tuple** provides named fields while retaining tuple behavior, for example `point.x`.
- A **small class** is appropriate when fields need to change or the record needs custom behavior.

Choose the simplest representation that matches whether the data is fixed, named, or mutable.

## Python Libraries Part 2

### `heapq`: Heaps and Priority Queues

`heapq` uses a list to represent a **min-heap**: the smallest element is at index `0`.

| Operation | Purpose | Typical complexity |
| :--- | :--- | :--- |
| `heapq.heapify(items)` | Convert a list to a heap in place | `O(N)` |
| `heapq.heappush(heap, item)` | Insert an item | `O(log N)` |
| `heapq.heappop(heap)` | Remove and return the smallest item | `O(log N)` |
| `heap[0]` | Read the smallest item without removing it | `O(1)` |
| `heapq.nlargest(k, items)` / `nsmallest` | Select the largest or smallest `k` items | Depends on `k` and input size |

For numeric values, a max-heap can be simulated by pushing negative values and negating them when read back. Heaps are useful when repeatedly retrieving the next smallest/largest item, including priority scheduling and top-`k` patterns.

### `bisect`: Binary Search Boundaries

`bisect` finds insertion positions in an **already sorted** list:

- `bisect_left(items, x)` returns the first position where `x` could go.
- `bisect_right(items, x)` returns the position after existing equal values.
- `insort_left()` and `insort_right()` find the boundary and insert there.

Finding the position takes `O(log N)`. Inserting into a Python list still takes `O(N)` in the worst case because later elements may have to shift.

The interval `[bisect_left(items, x), bisect_right(items, x))` spans the matching values; subtracting the endpoints gives their count. A returned insertion point does not prove that the value exists, so check the value at that index when doing an exact search.

### `itertools`: Combinations and Iteration

`itertools` provides iterator-based tools that can generate results one at a time:

| Tool | Use |
| :--- | :--- |
| `combinations(items, r)` | Choose `r` items where order does not matter |
| `combinations_with_replacement(items, r)` | Choose items where a position can be reused |
| `permutations(items, r)` | Generate ordered arrangements |
| `product(a, b)` | Generate Cartesian-product pairs |
| `chain(a, b)` | Iterate over sequences consecutively |
| `cycle(items)` / `repeat(value, n)` | Repeat values; use a bound for infinite iterators |
| `accumulate(items)` | Produce running totals (or another cumulative operation) |
| `groupby(items)` | Group **consecutive** equal keys |

These can reduce boilerplate, but the number of combinations/permutations can grow rapidly. Use them only when the generated search space is manageable. `groupby()` groups adjacent runs, so sort by the grouping key first if equal keys may be separated.

### `math`: Number and Geometry Helpers

Useful functions for DSA include:

- `math.gcd(a, b)` and `math.lcm(a, b)` for common divisors and multiples.
- `math.isqrt(n)` for the integer square root; divisor checks for primality need only test up to `isqrt(n)`.
- `math.factorial(n)`, `math.prod(values)`, `math.sqrt(x)`, and `math.pow(a, b)`.
- `math.ceil(x)` and `math.floor(x)` for rounding toward positive and negative infinity respectively.
- `math.pi`, `math.e`, logarithms, and trigonometric functions (angles for trig functions are in radians).
- `math.isfinite(x)` and `math.isinf(x)` for checking special floating-point values.

Use integer operations such as `isqrt()` when the problem is about integer boundaries; floating-point square roots can introduce precision considerations.

### `random`: Random Values and Sampling

`random` can generate values, select items, and shuffle a mutable sequence:

- `randint(a, b)` includes both endpoints.
- `randrange(start, stop, step)` excludes `stop`.
- `random()` returns a float from `0` up to (but not including) `1`.
- `choice(items)` picks one item.
- `sample(items, k)` samples distinct positions without replacement; duplicate values in the input can still both appear.
- `shuffle(items)` rearranges the list in place.

Randomized tests can help explore cases, but deterministic boundary tests are still important for debugging and interview explanations.

### Built-in Collections and String Operations

Part 2 revisits the built-in structures with their common operations:

- **Lists:** `append`, `extend`, `insert`, `remove`, `pop`, `index`, `count`, `sort`, `reverse`, `copy`, and `clear`.
- **Dictionaries:** key lookup and assignment, `get`, `update`, `keys`, `values`, `items`, `pop`, `popitem`, `copy`, and `clear`.
- **Sets:** membership, `add`, `remove`, `discard`, `pop`, and set algebra: `&` (intersection), `|` (union), `-` (difference), `^` (symmetric difference).
- **Strings:** indexing and slicing, including reverse slicing; `strip`, case conversion, `split`, `join`, `replace`, `find`, `rfind`, `count`, `startswith`, and `endswith`.

Remember: `remove(value)` finds a value; `pop(index)` removes by position from a list. For sets, `remove()` raises `KeyError` if an item is missing, while `discard()` does not. Strings are immutable; methods return new strings.

### `zip()`, Sorting Records, and `defaultdict`

`zip()` pairs values by position and stops when the shortest input is exhausted. For records, `sorted(rows, key=...)` sorts by a chosen field; use a tuple key such as `(score, name)` to define a tie-breaker.

`defaultdict` is useful for counting and grouping:

```python
from collections import defaultdict

groups = defaultdict(list)
for word in ["eat", "tea", "bat"]:
    key = "".join(sorted(word))
    groups[key].append(word)
```

Here, the sorted letters provide a canonical key, so anagrams share a group.

### `functools`, `operator`, `filter()`, and `map()`

- `functools.lru_cache` memoizes function results and can speed up repeated recursive subproblems such as Fibonacci.
- `functools.reduce(function, values, initial)` combines items into one accumulated result.
- `functools.partial(function, ...)` creates a callable with some arguments pre-filled.
- `functools.wraps` preserves wrapped-function metadata when writing decorators.
- `operator.add` and `operator.mul` provide function forms of common operators.
- `filter()` keeps items whose predicate is true; `map()` transforms items. List comprehensions are often a readable alternative when the output should be a list.

Memoization has a memory cost and a cache size/recursion limit to consider. Prefer a loop or dynamic programming when recursion depth or state size makes recursion unsuitable.

## Interview Patterns from the Articles

| Problem pattern | Useful tool | Core idea |
| :--- | :--- | :--- |
| Two Sum | Dictionary | Check whether the complement has already been seen; expected `O(N)` time and `O(N)` extra space |
| Group Anagrams | `defaultdict(list)` | Map each word to a canonical key such as its sorted letters |
| Top K Frequent Elements | `Counter` + `heapq` | Count values, then keep the strongest `k` candidates |
| LRU Cache | `OrderedDict` | Move used entries to the recent end and evict from the least-recent end |
| Sliding Window Maximum | `deque` | Keep candidate indices in decreasing-value order; each index enters and leaves at most once for `O(N)` total time |

These are patterns, not automatic solutions: verify constraints, tie-breaking rules, duplicates, and boundary cases before choosing a data structure.

## Choosing a Tool

```mermaid
flowchart TD
    A[What must the algorithm retrieve efficiently?] --> B{Smallest or largest repeatedly?}
    B -->|Yes| C[heapq]
    B -->|No| D{Find a boundary in sorted values?}
    D -->|Yes| E[bisect]
    D -->|No| F{Need values at both ends?}
    F -->|Yes| G[collections.deque]
    F -->|No| H{Need counts or grouped values?}
    H -->|Counts| I[Counter / dict]
    H -->|Groups| J[defaultdict]
    H -->|Membership only| K[set]
```

## Quick Takeaways

### Cumulative Summary

The page builds from **how Python programs run** to the language features and standard-library tools used to implement DSA solutions:

- **Program structure:** Python runs source from a script or interactively. Correct indentation, block syntax, and clear variable names make code readable and executable.
- **Core language:** Variables refer to dynamically typed values. `input()` returns strings, so convert values before numeric work. Operators, strings, comparisons, conditions, and loops express calculations and control flow.
- **Data and reuse:** Lists represent ordered mutable sequences; tuples represent fixed ordered records; sets store distinct values; dictionaries map keys to values. Functions organize reusable logic, while modules provide built-in and standard-library functionality.
- **Program behavior:** Understand mutation versus returned values, local scope and mutable objects, exceptions, file handling, and basic classes. These concepts help avoid subtle bugs when data moves through a solution.
- **Useful built-ins:** `len`, `sorted`, `min`, `max`, `sum`, `any`, `all`, `enumerate`, and `range` cover common counting, ordering, aggregation, and iteration needs.
- **Standard-library toolkit:** `Counter` and `defaultdict` help with frequencies and grouping; `deque` supports both-end operations; `heapq` supports repeated minimum/priority retrieval; `bisect` locates boundaries in sorted lists; `itertools` generates or combines sequences; `math` provides number helpers; `functools` supports caching and function composition.
- **Interview patterns:** Dictionaries support complement lookup and grouping; heaps support top-`k`; `OrderedDict` can model recency; and a deque can maintain candidates for sliding-window maximum.

### Keep These Library Takeaways

1. Prefer built-ins and standard-library tools when they express the operation clearly.
2. Know whether a method returns a new result or mutates the original object.
3. Use a structure based on the operation pattern: heaps for repeated priorities, `deque` for both ends, dictionaries for keyed lookup, and sets for uniqueness/membership.
4. Know the complexity and input assumptions: `bisect` expects sorted data; list insertion is still linear; iterator helpers may represent very large result sets.
5. Test duplicate values, missing keys, empty inputs, ties, and range boundaries.

### Interview Problem-Solving Checklist

1. **Clarify the contract.** Identify the expected input, output, rules, constraints, and any assumptions that are not stated. Ask about ambiguous behavior where appropriate.
2. **Work through examples.** Trace a normal case, then check boundaries and special valid cases: empty or one-item inputs, duplicates, negative values, ties, and missing matches.
3. **Start with a direct approach.** Explain a correct baseline solution before optimizing it; this makes trade-offs and the reason for an optimization clear.
4. **Choose structures from required operations.** Ask what must be retrieved or updated efficiently: membership, frequency, order, a priority, or values at both ends. Then choose a list, set, dictionary, `Counter`, heap, `bisect`, or deque accordingly.
5. **State assumptions and complexity.** Note requirements such as sorted input, whether operations mutate data, iterator size, and relevant time and space costs. Do not assume a library call makes an operation constant-time.
6. **Implement clearly.** Use meaningful names, correct input conversions, deliberate boundary comparisons, and functions where they make the logic easier to follow.
7. **Dry-run and test.** Trace important state changes, verify the result against the contract, and cover edge cases and tie-breaking rules. When debugging, find the first divergence from the expected behavior and fix its cause.
8. **Explain the choice.** Be ready to describe why the selected data structure fits the operation pattern, what alternatives exist, and what trade-offs the solution makes.

> **Interview principle:** Understand the problem and its constraints first; use Python syntax and libraries to express a justified algorithm, not as a substitute for reasoning.
