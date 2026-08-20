# Experiment 9: Simple Code Optimization Techniques

## AIM
To write a program using FLEX and BISON to implement simple code optimization techniques such as
constant folding, strength reduction and algebraic simplification, applied while parsing
three-address code style assignment statements.

## ALGORITHM
1. Use FLEX to tokenize the input statements into identifiers, numbers and operators, passing them to BISON.
2. In BISON, define a grammar for assignment statements of the form `id = expr ;`.
3. While reducing an `expr` production:
   - **Constant Folding:** if both operands are numeric constants, evaluate the operation
     immediately and replace it with the result.
   - **Algebraic Simplification:** apply rules such as `x + 0 -> x`, `x - 0 -> x`, `x * 1 -> x`,
     `x / 1 -> x`.
   - **Strength Reduction:** replace `x * 2` with `x + x`.
4. Print the optimized right-hand side once the statement is fully reduced.
5. Repeat for every statement until the input ends.

## PSEUDOCODE
```
FUNCTION reduce(op, left, right):
    IF isNumeric(left) AND isNumeric(right):
        result = evaluate(left op right)
        PRINT "Constant Folding:", left, op, right, "->", result
        RETURN result
    ELSE IF op == '+' AND right == "0": PRINT "Algebraic Simplification: x+0 -> x"; RETURN left
    ELSE IF op == '+' AND left  == "0": PRINT "Algebraic Simplification: 0+x -> x"; RETURN right
    ELSE IF op == '-' AND right == "0": PRINT "Algebraic Simplification: x-0 -> x"; RETURN left
    ELSE IF op == '*' AND right == "1": PRINT "Algebraic Simplification: x*1 -> x"; RETURN left
    ELSE IF op == '*' AND right == "2": PRINT "Strength Reduction: x*2 -> x+x"; RETURN (left + " + " + left)
    ELSE IF op == '/' AND right == "1": PRINT "Algebraic Simplification: x/1 -> x"; RETURN left
    ELSE RETURN (left + " " + op + " " + right)   // no optimization possible

GRAMMAR:
  stmt -> ID '=' expr ';'   { PRINT ID, "=", expr.value }
  expr -> NUM | ID
        | expr '+' expr  { expr.value = reduce('+', $1, $3) }
        | expr '-' expr  { expr.value = reduce('-', $1, $3) }
        | expr '*' expr  { expr.value = reduce('*', $1, $3) }
        | expr '/' expr  { expr.value = reduce('/', $1, $3) }
```

## PROCEDURE
1. Create `optimize.l` to tokenize identifiers, numbers, and `+ - * / = ;`.
2. Create `optimize.y` with the grammar and optimization logic in the semantic actions.
3. Compile:
   - `flex optimize.l`
   - `bison -d optimize.y`
   - `gcc lex.yy.c optimize.tab.c -o optimize -lfl`
4. Run `./optimize` and enter statements ending with `;` (terminate input with Ctrl+D).

## SAMPLE INPUT
```
a = 2 + 4;
b = d * 1;
c = s * 2;
```

## OUTPUT
```
$ flex optimize.l
$ bison -d optimize.y
$ gcc lex.yy.c optimize.tab.c -o optimize -lfl
$ ./optimize
Enter Three Address Code statements (end with Ctrl+D):
a = 2 + 4;
// Constant Folding: 2 + 4 -> 6
a = 6
b = d * 1;
// Algebraic Simplification: x * 1 -> x
b = d
c = s * 2;
// Strength Reduction: x * 2 -> x + x
c = s + s
```

## RESULT
Thus, the FLEX and BISON program for simple code optimization techniques - constant folding,
strength reduction, and algebraic simplification - was successfully implemented and tested with
various inputs.
