# Two-Pass TAC Compiler

A front-end compiler toolchain designed to analyze C-like source code, manage nested lexical scopes dynamically, and emit Three Address Code (TAC) as an intermediate representation.

##  Features
* **Lexical & Syntax Analysis:** Implemented using Flex (`lex_analyzer.l`) and Yacc.
* **Abstract Syntax Tree (AST):** Builds a structural node tree (`ast.h`) representing source blocks, conditional streams (`if`), loop structures (`while`, `for`), and functional nodes.
* **Scope-Aware Symbol Table:** Implements a nested hash-chained lookup system (`scope_table.h`) to keep track of variable declarations and avoid collisions across deep code blocks.
* **Code Generation:** Dynamically evaluates built AST structures to output Intermediate Three Address Code (TAC).


To compile the scanner, parser, link the compiler binaries, and test it against an input file, execute the automated shell script:

```bash
chmod +x script.sh
./script.sh
