# Forth-Workbench
A Forth Emulator 
# Forth Workbench

A Forth interpreter and IDE in a single self-contained HTML file. No build step, no dependencies, no network access needed. Open `forth-workbench.html` in any modern browser.

## Quick start

1. Open `forth-workbench.html`.
2. Pick a program from the **Examples** menu, or type your own in the editor.
3. Press **Run** (or `Ctrl+Enter`).
4. Try things interactively at the `>` prompt under the editor.

```forth
: SQUARE DUP * ;
7 SQUARE .      \ prints 49
```

## IDE features

| Feature | Description |
| --- | --- |
| **Run** | Executes the whole editor contents. The dictionary persists between runs. |
| **Step** | Executes one token or instruction at a time and highlights the current token in the editor. Press **Run** mid-step to continue to the end. |
| **Stop** | Halts a running program (useful for infinite loops) and clears the stacks. |
| **Reset** | Wipes the dictionary, memory, stacks and console. |
| **Interactive prompt** | Evaluates one line at a time. `Up` / `Down` recall history. |
| **Data / return stack** | Live display, top of stack on the right, shown in the current `BASE`. |
| **Words tab** | Lists every defined word. Your own definitions are highlighted. Click a word to insert it at the prompt. Use the filter box to search. |
| **Memory tab** | Hex and ASCII dump from any hex address. Shows the current `HERE`. |
| **Open / Save** | Load or download source as a `.fs` file. |
| **Status bar** | Shows ready / running / compiling state, total instructions executed, and current base. |

## Language reference

All words are case-insensitive. Cells are 32-bit signed integers. Memory is 256 KB, byte-addressed, little-endian. User data starts at `0x100`, and `BASE` lives at address 8.

### Stack

`DUP DROP SWAP OVER ROT -ROT NIP TUCK 2DUP 2DROP 2SWAP 2OVER ?DUP DEPTH PICK >R R> R@`

### Arithmetic and logic

`+ - * / MOD /MOD */ NEGATE ABS MIN MAX 1+ 1- 2* 2/ AND OR XOR INVERT LSHIFT RSHIFT RANDOM`

### Comparison

`= <> < > <= >= U< 0= 0< 0>` and the constants `TRUE` (-1) and `FALSE` (0).

### Memory

`@ ! C@ C! +! , C, HERE ALLOT CELLS CELL+ CHARS FILL ERASE BASE`

### Defining words

| Word | Purpose |
| --- | --- |
| `: name ... ;` | Define a word |
| `VARIABLE name` | Allocate one cell |
| `CONSTANT name` | `( n -- )` define a constant |
| `CREATE name` | Define a word that pushes its data address |
| `DOES>` | Give a `CREATE`d word run-time behaviour |
| `IMMEDIATE` | Mark the last word as immediate |
| `RECURSE` | Call the word being defined |
| `' name` / `[']` | Get an execution token |
| `EXECUTE` | Run an execution token |
| `[ ]` `LITERAL` | Switch to interpret mode and back, compile a value |

### Control flow

```forth
IF ... ELSE ... THEN
BEGIN ... UNTIL
BEGIN ... AGAIN
BEGIN ... WHILE ... REPEAT
limit start DO ... LOOP        \ also +LOOP, ?DO, I, J, LEAVE, UNLOOP
EXIT
```

Control words are compile-only and give an error if used at the prompt.

### Input and output

`. U. ? .S CR EMIT SPACE SPACES TYPE ." S" .( DUMP WORDS HEX DECIMAL BINARY CHAR [CHAR]`

Comments: `( inline )` and `\ to end of line`.

### Numbers

Literals are read in the current `BASE`. A character literal such as `'A'` pushes its ASCII code.

## Examples included

Hello words, Fibonacci, factorial (recursion), primes, FizzBuzz, arrays with `CREATE ... DOES>`, a star triangle, and variables with loops.

## Error handling

Errors print in the console and reset the stacks and compiler state. Typical messages:

- `stack underflow`
- `<word> ?` (unknown word)
- `division by zero`
- `bad address <n>`
- `control structure mismatch` / `unbalanced control structure`
- `return stack overflow` (runaway recursion)

## Design notes

- Colon definitions compile to arrays of small instruction objects, not text or machine code.
- The interpreter is a JavaScript generator that yields after each token and each instruction. **Step** advances it one `next()` at a time. **Run** drives it in 14 ms slices so the UI stays responsive and **Stop** always works.
- `DO` loops keep `limit` and `index` on the return stack. Loop termination uses the standard boundary-crossing test, so `+LOOP` with negative steps works.
- `DOES>` stores the remainder of the defining word's code on the most recently created word.

## Not implemented

`KEY` / `ACCEPT`, `VALUE` / `TO`, floating point, double-cell arithmetic, `ABORT"`, `MOVE`, `COUNT`, and block storage. The code is compact, and new primitives are one-liners in `Forth.prims()`.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+Enter` (editor) | Run |
| `Enter` (prompt) | Evaluate line |
| `Up` / `Down` (prompt) | History |

## Browser support

Any current Chrome, Edge, Firefox or Safari. Light and dark themes follow the system setting.
