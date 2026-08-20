# Experiment 4: Recognize a Valid Variable (Letter followed by Letters/Digits)

## AIM
To write a program to recognize a valid variable which starts with a letter followed by any number
of letters or digits using FLEX and BISON.

## ALGORITHM
**FLEX**
1. Declare the required header file and variable declaration within `%{ ... %}`.
2. FLEX requires regular expressions/patterns to identify tokens of lexemes for recognizing a valid variable.
3. FLEX calls `yywrap()` after input is over; return 1 when done, 0 if more processing is required.

**BISON**
1. Declare the required header file and variable declaration within `%{ ... %}`.
2. Define tokens in the first section and the associativity of operations.
3. Mention the grammar productions and the action for each production.
4. `$$` refers to the top-of-stack position; `$1` refers to the first value, `$2` to the second value.
5. Call `yyparse()` to initiate the parsing process.
6. `yyerror()` is called when none of the productions in the grammar match the input statement.

## PSEUDOCODE
```
TOKENS: LET (letter), DIG (digit)
GRAMMAR:
  variable -> var
  var      -> var DIG
            | var LET
            | LET

FUNCTION main():
    PRINT "Enter the variable:"
    CALL yyparse()
    IF parse succeeds THEN PRINT "Valid variable"

FUNCTION yyerror():
    PRINT "Invalid variable"
    EXIT
```

## PROCEDURE
1. Write `valvar.l` (FLEX) returning LET for letters and DIG for digits.
2. Write `valvar.y` (BISON) with grammar: variable must start with a LET, followed by any LET/DIG.
3. Compile:
   - `flex valvar.l`
   - `bison -d valvar.y`
   - `gcc lex.yy.c valvar.tab.c -o valvar -lfl`
4. Run: `./valvar` and enter test inputs like `abc1`, `var123`, `1abc`.

## OUTPUT
```
$ flex valvar.l
$ bison -d valvar.y
$ gcc lex.yy.c valvar.tab.c -o valvar -lfl
$ ./valvar
Enter the variable:
add
Valid variable
$ ./valvar
Enter the variable:
add1
Valid variable
$ ./valvar
Enter the variable:
1add
Invalid variable
```

## RESULT
Thus the program to recognize a valid variable which starts with a letter followed by any number of
letters or digits using FLEX and BISON was executed and verified successfully.
