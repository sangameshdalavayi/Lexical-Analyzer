Lexical Analyzer in C

A Lexical Analyzer is the first phase of a compiler. It reads a C source file character by character, identifies meaningful sequences called lexemes, and classifies them into different tokens.

This project implements a basic lexical analyzer in C that processes C source code and generates a token table containing the lexeme, token type, and source line number.

* Features
Recognizes C keywords
Identifies identifiers
Recognizes integer and basic floating-point constants
Handles operators such as:
+, -, *, /, %
++, --
+=, -=, /=
==, !=
<=, >=
&&, ||
Recognizes special symbols such as:
(), {}, []
;, ,, :, .
Handles string literals
Handles character constants
Handles single-line comments (//)
Handles multi-line comments (/* ... */)
Recognizes preprocessor directives such as #include
Maintains line numbers
Detects basic lexical errors
Stores recognized tokens using a Token structure and TokenType enumeration
Project Structure
Lexical_Analyzer/
│
├── main.c
├── lexer.c
├── lexer.h
├── input.c
└── README.md
main.c

Controls the lexical-analysis process, reads the source file, identifies characters and lexemes, creates tokens, and stores them in the token array.

lexer.c

Contains the implementation of:

Keyword checking
Comment handling
String handling
Character handling
Preprocessor handling
Token creation
Token storage
Token type conversion
Token printing
lexer.h

Contains:

TokenType enumeration
Token structure
Function declarations
MAX_TOKENS definition
Token Representation

Each token is stored using:

typedef struct
{
    char lexeme[100];
    TokenType type;
    int line;
} Token;

For example:

int a = 10;

is represented as:

Lexeme                    Token Type                     Line
----------------------------------------------------------------
int                       KEYWORD                          1
a                         IDENTIFIER                       1
=                         OPERATOR                         1
10                        CONSTANT                         1
;                         SPECIAL SYMBOL                   1
How It Works

The lexer reads the source file using fgetc():

             C Source File
                    │
                    ▼
          Read character by character
                    │
                    ▼
             Identify lexeme
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     Keyword    Identifier    Constant
        │           │           │
        └───────────┼───────────┘
                    ▼
              Create Token
                    │
                    ▼
              Store Token
                    │
                    ▼
              Display Token

For operators such as ==, +=, ++, and &&, the lexer uses lookahead to inspect the next character and determine the complete operator.

Comments are skipped instead of being stored as tokens.

Error Handling

The lexer detects basic lexical errors such as:

123abc
"Unterminated string
/* Unterminated comment

and invalid characters such as:

@

Example:

Lexical Error: Invalid numeric constant '123abc' at line 6
Concepts Used
C Programming
File Handling
Structures
Enumerations
Arrays
Pointers
Strings
Functions
Header Files
Command-Line Arguments
Character Processing
Lookahead
ungetc()
Tokenization
Lexical Analysis
Basic Compiler Design Concepts
Error Handling
Compilation

Compile the project using GCC:

gcc main.c lexer.c -o lexer

For additional compiler warnings:

gcc -Wall -Wextra main.c lexer.c -o lexer
Execution

Run the lexer by passing the C source file as a command-line argument:

./lexer input.c

Example:

./lexer input.c
Sample Input
#include <stdio.h>


int main()
{
    int a = 10; // initialize a


    if(a > 5)
    {
        printf("Hello World");
    }


    return 0;
}

Sample Output
===============================================================
                         LEXICAL ANALYZER
===============================================================


Lexeme                    Token Type                     Line
----------------------------------------------------------------
#include <stdio.h>        PREPROCESSOR                      1
int                       KEYWORD                           3
main                      IDENTIFIER                        3
(                         SPECIAL SYMBOL                    3
)                         SPECIAL SYMBOL                    3
{                         SPECIAL SYMBOL                    4
int                       KEYWORD                           5
a                         IDENTIFIER                        5
=                         OPERATOR                          5
10                        CONSTANT                          5
;                         SPECIAL SYMBOL                    5
if                        KEYWORD                           7
(                         SPECIAL SYMBOL                    7
a                         IDENTIFIER                        7
>                         OPERATOR                          7
5                         CONSTANT                          7
)                         SPECIAL SYMBOL                    7
...
Key Learning Outcomes

Through this project, I gained practical understanding of how a compiler's lexical-analysis phase works and how source code is converted into a stream of tokens. The project also strengthened my knowledge of C file handling, structures, enumerations, pointers, strings, modular programming, error handling, and character-by-character processing.

Future Enhancements
Support more C numeric formats such as hexadecimal and scientific notation
Expand the list of C/C language-specific tokens
Dynamically allocate token storage
Add a syntax-analysis/parser phase
Generate a complete intermediate representation for further compiler stages

Author
Sangamesh Dalavayi
Electronics and Communication Engineering | Embedded Systems
