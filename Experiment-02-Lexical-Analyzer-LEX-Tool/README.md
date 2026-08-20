# Experiment 2: Implement a Lexical Analyzer using LEX Tool

## AIM
To create a program that reads a C source code file and identifies individual tokens such as
identifiers, keywords, constants, operators, preprocessor directives, header files and delimiters,
using FLEX and its built-in regular expression matching.

## ALGORITHM
1. Start by defining patterns (using regular expressions) for each type of token (keywords,
   identifiers, numbers, operators, delimiters, etc.).
2. Set up a FLEX (`.l`) file with three parts: Definitions, Rules, C code (main function).
3. In the rules section, match each pattern with an action (e.g., print "Keyword" if a keyword is found).
4. Compile the FLEX program using the `flex` and `gcc` commands.
5. Run the compiled program and give it some C code as input.
6. The program will scan the input and print out each token type.
7. Stop after all tokens are processed.

## PSEUDOCODE
```
BEGIN
  DEFINE KEYWORD = int|float|char|double|void|for|while|if|else|return|struct|switch|case|break|do

  ON MATCH "#include"          -> PRINT "Preprocessor Directive : " + token
  ON MATCH "<" letters "." ">" -> PRINT "Header File : " + token
  ON MATCH KEYWORD              -> PRINT "Keyword : " + token
  ON MATCH identifier           -> PRINT "Identifier : " + token
  ON MATCH number                -> PRINT "Number : " + token
  ON MATCH relational operator   -> PRINT "Operator : " + token
  ON MATCH arithmetic/assignment operator -> PRINT "Operator : " + token
  ON MATCH delimiter ( ) { } ; , -> PRINT "Delimiter : " + token
  ON MATCH whitespace            -> skip

  FUNCTION main(inputFile):
      OPEN inputFile
      CALL yylex()   // applies all rules above, token by token
      PRINT "End of file"
END
```

## PROCEDURE
1. Create `lexer.l` with definitions, rules, and main().
2. Compile: `flex lexer.l`
3. Compile: `gcc lex.yy.c -o lexer -lfl`
4. Run: `./lexer iplex.c`

## OUTPUT
```
$ flex lexer.l
$ gcc lex.yy.c -o lexer -lfl
$ cat iplex.c
#include<stdio.h>
void main()
{
    int x;
    x = 10;
}
$ ./lexer iplex.c
Preprocessor Directive : #include
Header File             : <stdio.h>
Keyword                 : void
Identifier               : main
Delimiter                : (
Delimiter                : )
Delimiter                : {
Keyword                  : int
Identifier                : x
Delimiter                 : ;
Identifier                : x
Operator                  : =
Number                    : 10
Delimiter                 : ;
Delimiter                 : }

End of file
```

## RESULT
Thus, the FLEX program for implementation of a Lexical Analyzer was executed and verified successfully.
