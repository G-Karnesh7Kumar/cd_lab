# Experiment 6: Implementation of a Calculator using LEX and YACC

## AIM
To write a program to implement a Calculator using FLEX and BISON.

## ALGORITHM
1. Start the program.
2. In the definitions part of the FLEX file, include the regular definition for a digit.
3. In the rules part of the FLEX file, specify the pattern for a number and its action (return NUM
   with the numeric value in `yylval`) in `cal.l`.
4. In the BISON program, define grammar rules so that all arithmetic operations +, -, *, / are
   evaluated using operator precedence.
5. Display error if the input does not match the grammar.
6. Provide the input.
7. Verify the output.
8. End.

## PSEUDOCODE
```
TOKEN: NUM (double value)
PRECEDENCE: '+','-' (left, lower) < '*','/' (left, higher) < UMINUS (right, highest)

GRAMMAR:
  Statement -> E                { PRINT "Answer:", E }
             | Statement '\n'
  E -> E '+' E   { $$ = $1 + $3 }
     | E '-' E   { $$ = $1 - $3 }
     | E '*' E   { $$ = $1 * $3 }
     | E '/' E   { $$ = $1 / $3 }
     | NUM       { $$ = NUM }

FUNCTION main():
    PRINT "Enter the expression:"
    CALL yyparse()

FUNCTION yyerror(msg):
    PRINT msg
```

## PROCEDURE
1. Create `cal.l` to identify numbers using regular expressions; return token NUM, store value in `yylval`.
2. Create `cal.y` to define grammar rules for arithmetic expressions with `%left`/`%right` precedence.
3. Compile:
   - `flex cal.l`
   - `bison -d cal.y`
   - `gcc lex.yy.c cal.tab.c -o calc -lfl`
4. Run: `./calc` and enter arithmetic expressions.

## OUTPUT
```
$ flex cal.l
$ bison -d cal.y
$ gcc lex.yy.c cal.tab.c -o calc -lfl
$ ./calc
Enter the expression:
2+2
Answer: 4
```

## RESULT
Thus the program for implementing a calculator using FLEX and BISON was executed and verified successfully.
