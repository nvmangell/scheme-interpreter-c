# Scheme Interpreter (C)

A Scheme interpreter implemented in C, supporting tokenization, parsing, evaluation,
lexical scoping, and core Scheme primitives.

## Requirements
- macOS or Linux
- gcc

## Build
gcc -g -Wall -std=c99 *.c -o interpreter

## Run
echo "(+ 1 2)" | ./interpreter

Output:
3

## Multiple Expressions
printf "(define x 5)\n(+ x 2)\n" | ./interpreter

Output:
7
