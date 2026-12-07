# monty

**An interpreter for Monty `.m` bytecode files, written in C: a stack and queue (LIFO/FIFO) built on a doubly linked list. ALX Software Engineering programme project "0x19. C - Stacks, Queues - LIFO, FIFO".**

## What it does

`monty` reads a bytecode file line by line, runs one opcode per line and keeps its data in a doubly linked list that works either as a stack (default) or as a queue. Lines starting with `#` are skipped. Run without exactly one argument it prints `USAGE: monty file`; if the file cannot be opened it prints `Error: Can't open file <file>`.

## Supported opcodes

These are the opcodes registered in `get_opcodes.c`:

| Opcode | Description |
| --- | --- |
| `push n` | Pushes the integer `n` onto the stack (or queue) |
| `pall` | Prints all values |
| `pint` | Prints the value at the top |
| `pop` | Removes the top element |
| `swap` | Swaps the top two elements |
| `add`, `sub`, `mul`, `div`, `mod` | Arithmetic on the top two elements |
| `nop` | Does nothing |
| `pchar` | Prints the top value as an ASCII character |
| `pstr` | Prints the stack as a string |
| `rotl`, `rotr` | Rotates the stack to the top / to the bottom |
| `stack`, `queue` | Switches the data format to stack (LIFO) or queue (FIFO) |

## Files

| File | Description |
| --- | --- |
| `monty.h` | Header: `stack_t` and `instruction_t` structures and all prototypes |
| `main.c` | Entry point: reads the file and runs each line |
| `get_opcodes.c` | Maps an opcode name to its function |
| `opcode_instructions.c` to `opcode_instructions4.c` | Opcode implementations |
| `doubly_functions.c`, `malloc_functions.c`, `str_functions.c` | List, memory and string helpers |
| `bytecodes/` | Sample Monty bytecode files (`00.m`, `06.m`, ...) |
| `bf/` | Brainfuck sources (`1000-school.bf`, `1001-add.bf`, ...) from the project's extra tasks |

## Compile and run

```sh
gcc -Wall -Werror -Wextra -pedantic -std=c89 *.c -o monty
./monty bytecodes/00.m
```

Example bytecode file:

```
push 1
push 2
push 3
pall
```

which prints `3`, `2`, `1` on separate lines.

## Author

bereket-09
