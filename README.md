# Python Assessments

## Overview

A collection of dated Python assessments and standalone practice scripts. Each file is a separate exercise or example, so there is no single application to launch.

## Topics

| Assessment folders | What to explore |
| --- | --- |
| [Sep 4](Sep4th/), [Sep 21](sept21st/), [Sep 28](Sept28th/) | Calculators, grades, palindromes, and other introductory exercises |
| [Oct 5](Oct5th/), [Oct 12](Oct12th/), [Oct 19](Oct19th/), [Oct 26](Oct26th/) | Lists, strings, matrices, linear search, and number problems |
| [Nov 2](nov2nd/) | Search, sorting, and recursion, with extra [elite](nov2nd/elite/) and [story mode](nov2nd/story_mode/) exercises |
| [Nov 16](nov_16th/) | Expression evaluation, word break, and other algorithm exercises |
| [Nov 26: The Digital Translator](nov_26th/digital_translator.md) | A written exercise in turning everyday instructions into precise steps |

Other practice folders:

- [Special](Special/) — Big O, decorators, recursion, and hashing.
- [Personal](Personal/) — standalone Python experiments.
- [Cyxs](Cyxs/) — matrix exercises, including transposition.
- [N](N/) — FizzBuzz and a Tkinter quiz project.

## Tech Stack

- Python 3.12 (used to verify the commands below); the command-line examples use only the standard library.
- The [Tkinter quiz](N/project.py) also requires a Python installation with Tkinter support and a graphical display.

## How to Practice

Open a folder in the index, read a script, and predict what it will do before running it. Some scripts use a built-in example; others prompt for input. From the repository root:

```bash
python3 nov_16th/expr.py  # Evaluates the expression in the script
python3 Oct26th/prime.py  # Prompts you for an integer
```

Start with a small input such as `11` for the prime exercise, then try an edge case. There is no collection-wide test runner; to check Python syntax without running the exercises, use:

```bash
python3 -m compileall -q .
```

## Why This Project Exists

These assessments let you practise individual Python concepts in short sessions and compare different ways to solve problems as the exercises get more involved.
