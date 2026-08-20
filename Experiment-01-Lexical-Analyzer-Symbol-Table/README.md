# Experiment 1: Lexical Analyzer to Recognize Patterns in C (with Symbol Table)

## AIM
To develop a lexical analyzer using FLEX to recognize tokens such as identifiers, constants,
comments, and operators in a C program and to create a symbol table while recognizing identifiers.

## ALGORITHM
1. Start the program by including the necessary headers within the FLEX definitions section (`%{ ... %}`).
2. Define regular expressions for:
   - Identifiers: `[a-zA-Z_][a-zA-Z0-9_]*`
   - Constants: `[0-9]+`
   - Comments: `//.*` and `/* ... */`
   - Operators: `+ - * / = < >`
3. Declare a symbol table array (structure with name and type fields) in the definitions section.
4. Write rules in the rules section of the FLEX (`.l`) file:
   - When an identifier is recognized, call `insert()` to add it to the symbol table if not already present.
   - Print or categorize constants, operators, and comments as they are matched.
5. Use `yylex()` actions to print matched tokens and perform symbol table insertion.
6. In `main()`, open the input file, call `yylex()`, then print the symbol table.
7. Compile the FLEX file using `flex` and `gcc`. Execute the program with a sample C code input file.
8. Stop.

## PSEUDOCODE
```
BEGIN
  DEFINE regex patterns for identifier, constant, comment, operator
  DECLARE symtab[] as array of {name, type}
  DECLARE sc = 0  // symbol count

  FUNCTION lookup(name):
      FOR i = 0 to sc-1:
          IF symtab[i].name == name THEN RETURN i
      RETURN -1

  FUNCTION insert(name):
      IF lookup(name) == -1 THEN
          symtab[sc].name = name
          symtab[sc].type = 1
          sc = sc + 1

  ON MATCH comment  -> PRINT "Comment : " + token
  ON MATCH identifier -> insert(token); PRINT "Identifier : " + token
  ON MATCH constant  -> PRINT "Constant : " + token
  ON MATCH operator  -> PRINT "Operator : " + token
  ON MATCH whitespace -> skip

  FUNCTION main(inputFile):
      OPEN inputFile
      CALL yylex()   // scans entire file, applying rules above
      PRINT "SYMBOL TABLE"
      FOR i = 0 to sc-1:
          PRINT i+1, symtab[i].name
      CLOSE inputFile
END
```

## PROCEDURE
1. Create `symtab.l` with the definitions, rules, and symbol table logic.
2. Compile: `flex symtab.l`
3. Compile: `gcc lex.yy.c -o symtab -lfl`
4. Run: `./symtab input.c`

## OUTPUT
```
$ flex symtab.l
$ gcc lex.yy.c -o symtab -lfl
$ cat input.c
int a = 10; // sum variable
b = a + 5;
$ ./symtab input.c
Comment : // sum variable
Identifier : int
Identifier : a
Constant : 10
Operator : =
Identifier : b
Identifier : a
Operator : +
Constant : 5

SYMBOL TABLE
S.No Name
1 int
2 a
3 b
```

## RESULT
Thus the FLEX program to develop a lexical analyzer recognizing identifiers, constants, comments and
operators, and to build a symbol table, was executed and verified successfully.
