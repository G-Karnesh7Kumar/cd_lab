# Experiment 7: Generate Three Address Code using LEX and YACC

## AIM
To write a program using FLEX and BISON to generate three-address code (TAC) for a simple
arithmetic expression.

## ALGORITHM
**FLEX**
1. Include required headers and define tokens for identifiers, numbers, and operators.
2. Use regular expressions to identify identifiers and numeric constants.
3. Return appropriate tokens to BISON for parsing.

**BISON**
1. Declare tokens and define associativity for operators.
2. Use grammar rules to parse arithmetic expressions (e.g., `a = b + c * d`).
3. Generate three-address code during the parsing actions.
4. Maintain a temporary variable counter to represent intermediate results (e.g., `t1 = b * d`).

## PSEUDOCODE
```
GLOBAL tempCount = 1

GRAMMAR:
  stmt -> ID '=' expr    { PRINT ID, "=", expr.value }

  expr -> expr '+' expr {
              temp = "t" + tempCount++
              PRINT temp, "=", $1, "+", $3
              expr.value = temp
          }
  expr -> expr '-' expr  (similarly with '-')
  expr -> expr '*' expr  (similarly with '*')
  expr -> expr '/' expr  (similarly with '/')
  expr -> ID  { expr.value = ID }
  expr -> NUM { expr.value = NUM }

FUNCTION main():
    PRINT "Enter the expression:"
    CALL yyparse()   // prints generated TAC as a side effect of reductions
```

## PROCEDURE
1. Create `tac.l` to tokenize identifiers, numbers, and operators.
2. Create `tac.y` to parse expressions and generate TAC with temporary variables.
3. Compile:
   - `flex tac.l`
   - `bison -d tac.y`
   - `gcc tac.tab.c lex.yy.c -o tac -lfl`
4. Run: `./tac` and input `a = b + c * d`.

## OUTPUT
```
$ flex tac.l
$ bison -d tac.y
$ gcc tac.tab.c lex.yy.c -o tac -lfl
$ ./tac
Enter the expression:
a = b + c * d
t1 = c * d
t2 = b + t1
a = t2
```

## RESULT
Thus, the program to generate three-address code using FLEX and BISON was executed and verified successfully.
