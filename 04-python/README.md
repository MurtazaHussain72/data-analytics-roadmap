# Python for Data Analytics

## Why Python matters
Python supports data extraction, transformation, analysis, visualization, automation, and reproducible workflows. Learn core programming before relying heavily on libraries.

## Learning sequence
### Fundamentals
- Variables, naming, comments.
- int, float, str, bool, None.
- Operators and type conversion.
- Input and output.
- if, elif, else; for, while, break, continue.

### Data structures
- Lists, tuples, sets, dictionaries.
- Indexing, slicing, iteration, comprehensions.
- Mutability, copying, membership, and common methods.

### Functions and reusable code
- def, parameters, return values.
- Positional and keyword arguments.
- Default arguments, scope, docstrings.
- Lambda functions and basic functional patterns.

### Files and tooling
- Read and write text, CSV, and JSON.
- Paths and folders.
- Exceptions with try/except/finally.
- Context managers using with.
- Modules, imports, virtual environments, and Jupyter notebooks.

### Object-oriented programming basics
- Classes, objects, attributes, methods, and __init__.
- Encapsulation and inheritance concepts.
- Use OOP where it improves organization, not in every small script.

### Professional habits
Readable names, small functions, assertions, validation, logging basics, Git, reproducible environments, and dependency files.

## Example
```python
def calculate_net_sales(quantity: float, unit_price: float, discount_rate: float) -> float:
    if quantity < 0 or unit_price < 0:
        raise ValueError("Quantity and unit price must be non-negative.")
    if not 0 <= discount_rate <= 1:
        raise ValueError("Discount rate must be between 0 and 1.")
    gross = quantity * unit_price
    return gross * (1 - discount_rate)

print(calculate_net_sales(3, 250, 0.10))
```

## Practice tasks
1. Count word frequencies in a sentence.
2. Create a function that validates a sales record.
3. Read a CSV and report row count and column names.
4. Use a dictionary to count sales by category.
5. Handle a missing or invalid input file gracefully.
6. Split a long analysis into reusable functions.
7. Write a script that produces a summary report.

## Debugging checklist
Read the full traceback, inspect types and shapes, reproduce errors with small examples, check paths and environments, validate assumptions at function boundaries, and avoid silently swallowing exceptions.

## Interview questions
1. List vs tuple vs set?
2. Mutable vs immutable objects?
3. What is a dictionary?
4. What is a function's return value?
5. What is exception handling?
6. What is a virtual environment?
7. What is OOP and when is it useful?

## Completion checklist
- [ ] I can use conditions, loops, and core data structures.
- [ ] I can write and test reusable functions.
- [ ] I can read files and handle common errors.
- [ ] I understand basic classes and objects.
- [ ] I can organize a small analysis project into readable code.
