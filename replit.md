# C Data Structures Lab

## Overview
An educational C programming lab for students to practice implementing data structures (Lists and Stacks). Students implement functions in `exercises.c`, then run tests to verify their work.

## Project Structure
- `exercises.c` — Student implementation file (functions to be completed)
- `test.c` — Test suite that validates student implementations
- `test.sh` — Main script: compiles, runs tests, logs results, and optionally pushes to GitHub
- `arraylist.c` / `arraylist.h` — ArrayList (List TDA) implementation
- `stack.h` — Stack TDA built on top of ArrayList
- `log` — Auto-generated file tracking test results and commits

## Build & Run
- **Compiler:** GCC 14 (available via Nix)
- **Compile manually:** `gcc -g test.c -Wall -Werror -o a.out`
- **Run tests:** `bash test.sh`
- **Workflow:** "Run Tests" — runs `bash test.sh` in console mode

## Exercises
Students implement these functions in `exercises.c`:
1. `crea_lista` — Create a list
2. `sumaLista` — Sum elements of a list
3. `eliminaElementos` — Remove specific elements from a list
4. `copia_pila` — Copy a stack
5. `parentesisBalanceados` — Check balanced parentheses using a stack

## Notes
- No external dependencies — pure C with local headers
- `test.sh` auto-commits progress via Git after each run
- Optionally pushes to GitHub with a Personal Access Token (PAT)
