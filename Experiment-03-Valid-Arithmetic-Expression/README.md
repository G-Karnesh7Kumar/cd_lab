# Experiment 3: Recognize a Valid Arithmetic Expression (+, -, *, /)

## AIM
To write a program to recognize a valid arithmetic expression that uses the operators +, -, * and /
using FLEX and BISON.

## ALGORITHM
**FLEX**
1. Declare the required header file and variable declaration within `%{ ... %}`.
2. FLEX requires regular expressions to identify valid arithmetic expression token lexemes.
3. FLEX calls `yywrap()` after input is over; return 1 when done or 0 if more processing is required.

**BISON**
1. Declare the required header file and variable declaration within `%{ ... %}`.
2. Define tokens in the first section and the associativity of the operations.
3. Mention the grammar productions and the action for each production.
4. `$$` refers to the top-of-stack position; `$1`, `$2` refer to respective stack values.
5. Call `yyparse()` to initiate the parsing process.
6. `yyerror()` is called when no production in the grammar matches the input statement.

## PSEUDOCODE
```
TOKENS: ID, DIG
GRAMMAR:
  stmt  -> expn
  expn  -> expn '+' expn
         | expn '-' expn
         | expn '*' expn
         | expn '/' expn
         | '-' expn        (unary minus, highest precedence)
         | '(' expn ')'
         | DIG
         | ID

FUNCTION main():
    PRINT "Enter the Expression"
    CALL yyparse()          // reads tokens from FLEX, matches against grammar
    IF parse succeeds THEN PRINT "valid Expression"

FUNCTION yyerror():
    PRINT "Invalid Expression"
    EXIT
```

## PROCEDURE
1. Write `art_expr.l` (FLEX) defining ID, DIG, operators, and whitespace skipping.
2. Write `art_expr.y` (BISON) defining tokens, precedence and grammar rules.
3. Compile:
   - `flex art_expr.l`
   - `bison -d art_expr.y`
   - `gcc lex.yy.c art_expr.tab.c -o art_expr -lfl`
4. Run: `./art_expr` and enter expressions.

## OUTPUT
```
$ flex art_expr.l
$ bison -d art_expr.y
$ gcc lex.yy.c art_expr.tab.c -o art_expr -lfl
$ ./art_expr
Enter the Expression
a+b*c-d/e
valid Expression
$ ./art_expr
Enter the Expression
a=b
Invalid Expression
```

## RESULT
Thus the program to recognize a valid arithmetic expression that uses operators +, -, * and / using
FLEX and BISON was executed and verified successfully.
