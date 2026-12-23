# Python for Data Analytics

![Python](https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-blue?style=for-the-badge)

[![Basics](https://img.shields.io/badge/01-Basics-3776AB?style=flat-square)](#1-python-fundamentals) [![Functions](https://img.shields.io/badge/02-Functions-3776AB?style=flat-square)](#5-functions) [![Files](https://img.shields.io/badge/03-Files_and_APIs-3776AB?style=flat-square)](#8-files-and-data-formats) [![Projects](https://img.shields.io/badge/04-Projects-orange?style=flat-square)](#14-practical-projects)

**Roadmap:** [Home](../README.md) · [NumPy & Pandas](../05-numpy-pandas/README.md) · [EDA](../06-data-cleaning-eda/README.md)

## Learning outcomes
Write readable Python programs, understand core data structures, create reusable functions, handle files and errors, work with APIs and JSON, automate repetitive tasks and organise analysis projects.

## 1. Python fundamentals
- Installation, interpreter, scripts, IDEs, notebooks and virtual environments.
- Variables, naming rules, comments and indentation.
- int, float, str, bool, None and type conversion.
- Arithmetic, comparison, logical, assignment, identity and membership operators.
- Input/output, f-strings and formatting.
- Mutable vs immutable objects; object identity and equality.

## 2. Control flow
- if, elif, else and nested conditions.
- for and while loops; range and enumerate.
- break, continue and pass.
- Iterating over strings, lists, dictionaries and files.
- Loop design, termination conditions and off-by-one errors.

## 3. Data structures
- Lists: indexing, slicing, append, extend, insert, remove, pop, sort and copy.
- Tuples: immutability and unpacking.
- Sets: uniqueness, union, intersection, difference and membership.
- Dictionaries: keys, values, items, get, update, pop and nested structures.
- Comprehensions for list, set and dictionary.
- Choosing the right structure for lookup, ordering and uniqueness.

## 4. Strings and common operations
- Indexing, slicing, split, join, strip, replace, find and count.
- Case conversion and string formatting.
- Membership checks and basic validation.
- Regular expressions: pattern matching, groups, substitutions and validation awareness.

## 5. Functions
- def, parameters, arguments and return.
- Positional, keyword, default and variable-length arguments (*args, **kwargs).
- Local/global scope and lifetime.
- Docstrings, type hints and readable function design.
- Lambda functions; map, filter and sorted key functions.
- Recursion awareness; prefer iteration when simpler.
- Pure functions, side effects and reusable modules.

## 6. Comprehensions and functional patterns
- List, dictionary and set comprehensions.
- Generator expressions and lazy evaluation.
- zip, enumerate, any, all, map, filter and sorted.
- Understand readability and avoid overly dense one-liners.

## 7. Object-oriented programming
- Class, object, attribute, method and __init__.
- Instance vs class attributes.
- Encapsulation and properties.
- Inheritance, method overriding and super().
- Composition vs inheritance.
- Special methods such as __str__ and __repr__.
- When OOP helps organise a larger workflow and when simple functions are enough.

## 8. Files and data formats
- File paths, working directory and pathlib.
- Read/write text files; modes and encoding.
- Context managers with with.
- CSV and JSON reading/writing using standard libraries.
- Parse JSON objects and lists; handle missing keys safely.
- Pickle awareness and security caution: never load untrusted pickle files.
- File existence, directory creation and batch file processing.

## 9. Errors, exceptions and debugging
- Syntax, runtime, type, value, key, index and file errors.
- try, except, else, finally and raise.
- Create meaningful error messages; avoid broad silent exception handling.
- Read tracebacks from bottom upward to locate the failure.
- Debug with print, debugger, assertions and small reproducible examples.
- Logging basics and input validation.

## 10. Modules, packages and environments
- import, from ... import, aliases and __name__ == "__main__".
- Standard library vs third-party packages.
- pip and conda environment basics.
- requirements.txt and environment reproducibility.
- Jupyter notebooks: cells, kernel, execution order and restart/run-all.
- Keep code, data, outputs and documentation organised.

## 11. APIs and web data
- HTTP request/response concepts, endpoints, query parameters, headers and status codes.
- GET vs POST at a conceptual level.
- JSON responses and nested data.
- Use requests where installed; handle timeouts and HTTP errors.
- Pagination, rate limits and API keys; store secrets in environment variables.
- Respect API terms and never commit credentials to GitHub.

## 12. Automation and productivity
- Batch file renaming and processing.
- Read multiple CSV files and combine results.
- Generate scheduled or repeatable reports.
- Email/report automation awareness, with privacy and access controls.
- Command-line arguments and basic scripts.
- Use logging and validation for reliable automation.

## 13. Code quality and professional habits
- PEP 8 naming and formatting.
- Small functions, clear names and comments that explain why.
- Assertions and simple tests.
- Git commits and reproducible folder structure.
- Avoid hard-coded machine-specific paths.
- Separate configuration from logic.

## 14. Practical projects
1. Sales calculator with validated inputs.
2. CSV summary script with row counts, missing values and totals.
3. Folder consolidator for monthly sales files.
4. API data collector that handles pagination and errors.
5. Automated exception report for invalid transactions.
6. Reusable command-line report generator.

## 15. Interview preparation
- List vs tuple vs set vs dictionary.
- Mutable vs immutable; shallow vs deep copy.
- == vs is.
- break vs continue vs pass.
- Parameters vs arguments; return vs print.
- *args and **kwargs.
- List comprehension vs generator.
- What is OOP? Explain inheritance and composition.
- How do you handle exceptions and read a traceback?
- How would you process multiple large CSV files?
- How do you protect API keys and reproduce an environment?

## Completion checklist
- [ ] I can use conditions, loops and core data structures.
- [ ] I can write reusable functions and basic classes.
- [ ] I can read and write CSV/JSON and handle exceptions.
- [ ] I can work with APIs and protect credentials.
- [ ] I can automate a repeatable reporting task.
- [ ] I can organise and explain a small Python project.
