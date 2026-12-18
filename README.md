# Python: The Basics

A beginner-to-intermediate Python study notebook, written as a single Jupyter Notebook (`Python_The_Basics.ipynb`). It walks through the language from "how Python runs your code" to files, exceptions and testing, with short explanations in Markdown and runnable examples in code cells.

> Prepared by **Medhat Sharaf**.

## What's inside

| # | Section | What you will find |
|---|---|---|
| 1 | Introduction | What Python is, how it runs your code (bytecode and the PVM) |
| 2 | Variables | Comments, `input()`, naming rules, data types, numbers, strings and string methods, "everything is an object", booleans, `None`, the Zen of Python |
| 3 | Data Structures | Overview of Python's built-in containers |
| 4–9 | Sequences | Ordered vs unordered sequences, iterables, lists (copying, slicing, comprehensions, `extend()`, `clear()`), tuples, strings as sequences, sets |
| 10 | Dictionaries | Creating, modifying and nesting dictionaries, `get()`, `update()`, `setdefault()`, `collections` overview |
| 11 | Strings: A Deeper Look | `format()`, f-strings, splitting and joining, character checks, raw strings |
| 12 | `if` / `elif` / `else` | Conditions, indentation, the ternary expression |
| 13 | Loops | `while` and `for`, `break`, `continue`, `for ... else` |
| 14 | Word Count | A small practical example, including `collections.Counter` |
| 15 | Functions | Terminology, benefits, `*args` / `**kwargs`, unpacking arguments, scope (LEGB), recursion |
| 16 | Working with Files — Basics | `with`, open modes, reading and writing methods, a basic file example, `map()`, `reduce()`, `zip()`, `any()` / `all()`, `reversed()`, `round()`, lambda functions, and iterators, generators and decorators |
| 17 | Object-Oriented Programming | Classes, `__init__`, `self`, properties, dunder methods, inheritance, composition, bank-account and deck-of-cards examples |
| 18 | Modules, Packages, Libraries | Imports and the standard library (`os`, `glob`, `re`, `sys`, `datetime`, `math`, `decimal`, `typing`, `random`, `collections`, `string`, and more) |
| 19 | Working with Files — Text, CSV, and JSON | Reading and writing `.txt`, `.csv` and `.json` files |
| 20 | Testing and Exceptions | `try` / `except` / `else` / `finally`, `raise`, custom exceptions, `doctest`, the Water Jug bonus example |

The notebook starts with a clickable **Table of Contents**.

## Getting started

1. Install Python 3 and Jupyter (`pip install notebook`, or use JupyterLab / VS Code).
2. Clone or download this repository.
3. Open the notebook:

   ```bash
   jupyter notebook Python_The_Basics.ipynb
   ```

4. Read a section, then run its code cells with `Shift + Enter`.

## Files the notebook expects

Keep these next to the notebook so every cell can run:

- `images/` — pictures used in the Markdown cells (`1.png` to `7.png`).
- `card_images/` — the 52 playing-card pictures used by the Deck of Cards example.
- `card.py` and `deck.py` — small local modules imported by the Card and Deck of Cards example in the OOP section.
- Data files used in the Files sections: `names.csv`, `names_tabs.csv`, `pi_digits.txt`, `pi_million_digits.txt`, `us_states.json` and `eq_data_1_day_m1.json`.

Some cells create files in the notebook's working folder when you run them (`nfile.txt`, `names2.csv`, `programming.txt`). One example opens `demofile.txt` on purpose, without creating it, to show a `FileNotFoundError`.

## Optional libraries

Most of the notebook uses only the standard library. A few examples need extra packages:

```bash
pip install matplotlib plotly
```

- `matplotlib` — the Deck of Cards example displays card images.
- `plotly` — the earthquake JSON example draws a world map.

## Tips for using it

- **Run cells in order.** Later examples reuse variables defined earlier.
- **Some cells fail on purpose** to demonstrate an error (for example, trying to change a character of a string). With *Run All*, the notebook stops at the first error, so run section by section or skip those cells.
- Edit the examples and re-run them; the notebook is meant to be experimented with.

## Status

This is a living study notebook. Some sections are still being expanded, and the topics list above reflects what the notebook currently covers.
