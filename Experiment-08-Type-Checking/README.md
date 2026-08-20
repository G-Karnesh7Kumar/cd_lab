# Experiment 8: Implement Type Checking using LEX and YACC

## AIM
To write a program using FLEX and BISON to implement type checking of variables in simple
declarations and expressions, using a symbol table built during parsing.

## ALGORITHM
1. Start the program.
2. Use FLEX to tokenize keywords (int, float), identifiers, numbers and operators, passing them to BISON.
3. In BISON, define grammar rules for declaration statements and assignment statements.
4. On a declaration (e.g. `int a;`), insert the variable name and its type into the symbol table.
5. On an assignment (e.g. `a = b + c;`), look up the types of the result variable and operands in
   the symbol table.
6. If a variable used is not found in the symbol table, report it as undefined.
7. If all types match, print "No type mismatch"; otherwise print "Type mismatch".
8. End the program.

## PSEUDOCODE
```
STRUCT sym { name, type }
TABLE table[50], n = 0

FUNCTION insert(name, type):
    table[n] = {name, type}; n = n + 1

FUNCTION typeOf(name):
    FOR each entry in table:
        IF entry.name == name THEN RETURN entry.type
    RETURN "undefined"

GRAMMAR:
  decl   -> INT ID ';'    { insert(ID, "int") }
          | FLOAT ID ';'  { insert(ID, "float") }
  assign -> ID '=' expr ';' {
              lt = typeOf(ID)
              IF lt == "undefined" THEN PRINT "Undefined variable"
              ELSE IF lt == expr.type THEN PRINT "No type mismatch"
              ELSE PRINT "Type mismatch"
          }
  expr   -> ID                { expr.type = typeOf(ID) }
          | NUM                { expr.type = "int" }
          | expr op expr       { expr.type = (types equal) ? that type : "mismatch" }

FUNCTION main():
    PRINT "Enter declarations and expressions:"
    CALL yyparse()
```

## PROCEDURE
1. Create `typecheck.l` for keywords, identifiers, numbers, operators.
2. Create `typecheck.y` with grammar rules, symbol table, and type-check logic.
3. Compile:
   - `flex typecheck.l`
   - `bison -d typecheck.y`
   - `gcc lex.yy.c typecheck.tab.c -o typecheck -lfl`
4. Run: `./typecheck` and input declarations/expressions ending with `;`.

## OUTPUT
```
$ flex typecheck.l
$ bison -d typecheck.y
$ gcc lex.yy.c typecheck.tab.c -o typecheck -lfl
$ ./typecheck
Enter declarations and expressions:
int a;
int b;
int c;
a = b * c;
No type mismatch in expression: a = ...

$ ./typecheck
Enter declarations and expressions:
int a;
float b;
int c;
a = b + c;
Type mismatch in assignment to a
```

## RESULT
Thus, the FLEX and BISON program for type checking was successfully implemented. The program builds
a symbol table from declarations and checks type consistency in assignment expressions.
