# Experiment 5: Recognize Valid Control Structures Syntax of C

## AIM
To write a program to recognize a valid control structure syntax of C language (such as for loop,
while loop, if-else, if-else-if, switch-case, etc.) using FLEX and BISON.

## ALGORITHM
**FLEX**
1. Start the FLEX program with required header files and token declarations.
2. Define regular expressions for control keywords such as if, else, for, while, switch, case, etc.
3. Return appropriate tokens for each keyword to BISON.

**BISON**
1. Include header files and token declarations.
2. Define grammar rules to match valid syntax for: if statement; if-else and if-else-if ladder;
   while and for loops; switch-case structure.
3. Implement `yyparse()` to start parsing and `yyerror()` for invalid inputs.

## PSEUDOCODE
```
TOKENS: IF ELSE FOR WHILE SWITCH CASE DEFAULT ID NUM
        LBRACE RBRACE LPAREN RPAREN COLON SEMICOLON EQ LE GE LT GT ASSIGN

GRAMMAR:
  program    -> stmt_list
  stmt_list  -> stmt_list stmt | stmt
  stmt       -> if_stmt | while_stmt | for_stmt | switch_stmt
  if_stmt    -> IF ( cond ) stmt
              | IF ( cond ) stmt ELSE stmt
  while_stmt -> WHILE ( cond ) stmt
  for_stmt   -> FOR ( ID = NUM ; cond ; ID = ID ) stmt
  switch_stmt-> SWITCH ( ID ) { case_list }
  case_list  -> case_list CASE NUM : stmt
              | case_list DEFAULT : stmt
              | CASE NUM : stmt
              | DEFAULT : stmt
  cond       -> ID relop NUM
  relop      -> EQ | LE | GE | LT | GT

FUNCTION main():
    PRINT "Enter a C control structure syntax:"
    CALL yyparse()
    IF parse succeeds THEN PRINT "Valid control structure syntax."

FUNCTION yyerror():
    PRINT "Invalid control structure syntax."
```

## PROCEDURE
1. Write `control.l` (FLEX) to tokenize control structure keywords.
2. Write `control.y` (BISON) with grammar rules for C control structures.
3. Compile:
   - `flex control.l`
   - `bison -d control.y`
   - `gcc lex.yy.c control.tab.c -o control -lfl`
4. Run: `./control` and input sample control structures.

## OUTPUT
```
$ flex control.l
$ bison -d control.y
$ gcc lex.yy.c control.tab.c -o control -lfl
$ ./control
Enter a C control structure syntax:
if (x < 5) { y = 10; }
Valid control structure syntax.
```

## RESULT
Thus the program to recognize a valid control structure syntax of C language (for loop, while loop,
if-else, if-else-if, switch-case, etc.) using FLEX and BISON was executed and verified successfully.
