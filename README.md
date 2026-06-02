# MiniC Extended Compiler

A comprehensive compiler for an extended version of the MiniC language, featuring lexical, syntactic, and semantic analysis with enhanced error detection and symbol table management.

## Author Information

**Name**: Octavio Salvador Villegas Navarro  
**Email**: octavio.villegas7760@alumnos.udg.mx
**Student ID**: 221977608
**Course**: Compilers
**Project**: Extended MiniC Compiler  
**Language**: C (implementation), MiniC (target language)  
**Tools**: Flex, Bison, GCC  
**Demo video**: https://drive.google.com/file/d/1Pyp5K7ikfK2nhYxfQ7Ppkw7UjgoJAHyc/view?usp=sharing 

## Description

This project implements a complete compiler front-end for MiniC, a simplified C-like language. The compiler performs lexical analysis (tokenization), syntactic analysis (parsing), and semantic analysis (type checking, scope management, and symbol table construction). It includes extensive error detection and reporting capabilities for both syntactic and semantic errors.

## Features

### Lexical Analysis (Scanner)
- **Keywords**: `int`, `func`, `return`, `if`, `#include`, `#define`
- **Operators**: `+`, `-`, `*`, `/`, `=`
- **Delimiters**: `(`, `)`, `{`, `}`, `,`, `;`
- **Identifiers**: Variable and function names
- **Literals**: Integer numbers and string literals
- **Comments**: Single-line (`//`) and multi-line (`/* */`)
- **Preprocessor directives**: `#include` and `#define` support

### Syntactic Analysis (Parser)
- **Program structure**: Preprocessor directives, global declarations, and function definitions
- **Function declarations**: `func` keyword with parameter lists
- **Variable declarations**: `int` type declarations
- **Statements**: Assignments, function calls, return statements, if statements, and blocks
- **Expressions**: Arithmetic expressions with `+`, `-`, `*`, `/` operators
- **Macro definitions**: `#define` with various formats

### Semantic Analysis
- **Symbol table management**: Tracks variables, functions, and macros with scope information
- **Scope management**: Proper handling of global and local scopes with nested blocks
- **Type checking**: Validates variable and function usage
- **Error detection**:
  - Macro redefinition
  - Variable redeclaration
  - Undeclared variable usage
  - Function redeclaration
  - Function call argument count mismatch
  - Undeclared function calls
  - Out-of-scope variable access
- **Warnings**:
  - Unused variable detection
- **Symbol table output**: Displays all active symbols with their attributes

## Requirements

- **Flex** (Fast Lexical Analyzer Generator) - version 2.5 or higher
- **Bison** (GNU Parser Generator) - version 3.0 or higher
- **GCC** (GNU Compiler Collection) - version 4.8 or higher
- **Make** (optional, for automated builds)

### Installation on macOS
```bash
brew install flex bison gcc
```

### Installation on Linux (Ubuntu/Debian)
```bash
sudo apt-get install flex bison gcc
```

## Compilation Instructions

### Method 1: Manual Compilation
```bash
cd minic-extended-compiler

# Generate parser files from Bison grammar
bison -d parser.y

# Generate lexer from Flex specification
flex scanner.l

# Compile the compiler
gcc -o parser parser.tab.c lex.yy.c

# Alternative: If you encounter linking issues, try:
gcc -o parser parser.tab.c lex.yy.c -lfl
```

### Method 2: Using Make (if Makefile is available)
```bash
cd minic-extended-compiler
make
```

## Usage

### Basic Usage
```bash
./parser <input_file.c>
```

### Examples

#### Test with correct code:
```bash
./parser test-correct.c
```

Expected output:
```
Análisis completado con 0 error(es) semántico(s).

=== TABLA DE SÍMBOLOS ===
Nombre          Clase        Tipo     Ámbito  Aridad  
----------------------------------------------------------------
MAX             macro        int      0        -       
PI              macro        int      0        -       
suma            función     int      0        2       
main            función     int      0        0       

No se encontraron variables sin usar.
```

#### Test with incorrect code:
```bash
./parser test-incorrect.c
```

Expected output (9 semantic errors):
```
Error semántico: macro 'MAX' ya definida
Error semántico: redeclaración de variable 'global'
Error semántico: variable 'c' no declarada
Error semántico: función 'suma' ya declarada
Error semántico: variable 'w' no declarada
Error semántico: función 'noExiste' no declarada
Error semántico: variable 'condicion' no declarada
Error semántico: variable 'z' no declarada
Error semántico: variable 'noDeclarada' no declarada
Análisis completado con 9 error(es) semántico(s).

=== TABLA DE SÍMBOLOS ===
...

Advertencia: variable 'global' declarada pero no usada
```

## Test Files

### test-correct.c
A valid MiniC program that demonstrates all supported language features:
- Preprocessor directives (`#include`, `#define`)
- Global variable declarations
- Function definitions with parameters
- Local variable declarations
- Arithmetic expressions
- Function calls
- Control flow (if statements)
- Return statements
- Proper scoping

This file should compile without any errors or warnings.

### test-incorrect.c
A MiniC program designed to trigger various semantic errors:
- **Macro redefinition**: Defining `MAX` twice
- **Variable redeclaration**: Declaring `global` twice
- **Undeclared variable usage**: Using variable `c` without declaration
- **Function redeclaration**: Declaring `suma` function twice
- **Undeclared variable in expression**: Using `w` without declaration
- **Function call with wrong argument count**: Calling `suma` with 1 argument instead of 2
- **Undeclared function call**: Calling `noExiste` which doesn't exist
- **Undeclared variable in condition**: Using `condicion` without declaration
- **Out-of-scope variable access**: Using `z` outside its scope
- **Undeclared variable in return**: Returning `noDeclarada` which doesn't exist
- **Unused variable warnings**: Variables `y` and `noUsada` declared but not used

This file should produce multiple semantic errors and warnings.

## Project Structure

```
minic-extended-compiler/
├── scanner.l              # Flex lexical analyzer specification
├── parser.y               # Bison parser grammar and semantic rules
├── test-correct.c         # Test file with valid MiniC code
├── test-incorrect.c       # Test file with semantic errors
└── README.md             # This file
```

## Language Grammar

### Program Structure
```
program → preprocessor_directives declarations

preprocessor_directives → #include <header> | #define MACRO value | ε

declarations → declaration | declarations declaration

declaration → int ID; | func ID(parameters) { statements }
```

### Statements
```
statement → int ID;
          | ID = expression;
          | ID(arguments);
          | return ID;
          | if (ID) { statements }
          | { statements }
```

### Expressions
```
expression → ID
           | expression + expression
           | expression - expression
           | expression * expression
           | expression / expression
```

## Symbol Table

The compiler maintains a symbol table with the following information for each symbol:
- **Name**: Identifier name
- **Class**: Variable, function, or macro
- **Type**: Data type (currently only `int` supported)
- **Scope**: Scope level (0 for global, >0 for local)
- **Arity**: Number of parameters (for functions only)
- **Active**: Whether the symbol is currently in scope
- **Used**: Whether the symbol has been referenced

## Error Handling

### Semantic Errors
The compiler detects and reports the following semantic errors:
1. Macro redefinition
2. Variable redeclaration in the same scope
3. Use of undeclared variables
4. Function redeclaration
5. Function call with incorrect number of arguments
6. Call to undeclared function
7. Use of out-of-scope variables

### Warnings
The compiler issues warnings for:
1. Variables declared but never used

### Syntactic Errors
Bison automatically handles syntactic errors and reports the line number where the error occurred.

## Implementation Details

### Scope Management
- Global scope: Level 0
- Function scope: Level 1
- Nested block scopes: Level 2+
- Symbols are marked as inactive when leaving their scope
- Scope-based symbol lookup ensures proper variable shadowing

### Type System
- Currently supports only `int` type
- Type checking for assignments and expressions
- Function return type validation

### Symbol Table Operations
- `agregar_variable()`: Add variable to symbol table
- `agregar_funcion()`: Add function to symbol table
- `agregar_macro()`: Add macro to symbol table
- `buscar_tipo_variable()`: Look up variable type
- `buscar_aridad_funcion()`: Look up function arity
- `marcar_variable_usada()`: Mark variable as used
- `verificar_llamada_funcion()`: Validate function calls

## Limitations

- Only `int` data type is supported
- No support for arrays or pointers
- No support for structs or unions
- Limited expression evaluation (no operator precedence beyond grammar)
- No optimization passes
- No code generation (front-end only)

## License

This project is created for educational purposes as part of a compilers course.

## Acknowledgments

- Flex and Bison documentation
- Compiler design principles and techniques
- Course materials and examples

---

**Note**: This compiler is a learning project and is not intended for production use. It demonstrates fundamental compiler construction techniques including lexical analysis, parsing, and semantic analysis.
