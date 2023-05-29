# Advanced Parsing

## Ampersand Commands

The parser imposes limits on ampersand syntax.  It recognizes function-like and statement-like syntax.  The function-like syntax is

`& [name|overload] (expr[{,expr}])`

The statement-like syntax takes the forms:

`& str|overload [sep1] [amp_args]`

`& name [sep1 amp_args]`

where

* `amp_args = expr[{,expr}] [{sep2 expr[{,expr}]}] `
* `sep2` is `TO`, `AT`, `STEP`, `THEN`, `GOTO`, `GOSUB`, or any of the characters `!@#;_{}[]\|`
* `sep1` adds to `sep2` the characters `^*-=+,.<>/`
* `overload` is any word-like reserved token
* `name` is a name satisfying the rules for real variables

Examples:

```bas
10 & bessel (c1*x,n,ans)
20 & ("cosh",c2*x,ans)
30 & print "using";"0.000";a$
31 & "print using" > "0.000";a$
32 & prusng > "0.000";a$
40 & "draw3d" x,y,z to u,v,w
50 & line3d at x,y,z to u,v,w
60 & mode = 1
```

As an anti-example, the classic `print usng` syntax is not accepted:

```bas
10 & print usng > "0.000";a$: rem  not accepted!
```

To understand why, consider: is `usng` a variable?  If yes, then is `print usng > "0.000"` trying to print an erroneous expression?

## Embedded Characters

Applesoft programs that originate from a tokenized file can have unexpected characters in string literals or comments.  For example, a carriage return or line feed could be embedded in a comment in order to produce a certain effect when the user types `LIST`.  The recommended way to handle this is to replace such characters with hex escapes during detokenization.  For example, if some comment text is tokenized as `6e756d0d313233`, it should be detokenized as `num\x0d123`.  Here, `\x0d` is the hex escape for the carriage return.  The tokenizer similarly has to recognize the hex escapes and translate them back to embedded characters.

The parser itself is not aware of escape sequences, but this is fairly easy to handle downstream.  The only nodes where this should be needed are `str`, `comment_text`, `data_str`, and `data_literal`.

*Escapes should be kept to a minimum since other tools will probably not handle them.*

## Tokenization

Tokenizing a file is a matter of walking the syntax tree and mapping each syntax node into its corresponding bytes.  The recipe is as follows:

* Upon entering a `line` node, leave 16 bits for a link address
* Convert `linenum` to a 16 bit unsigned integer
* Node types prefixed with `tok_` are mapped to the corresponding negative ASCII byte
* For any other node type, trim leading spaces, transform into ASCII bytes, transform hex escapes if applicable
* Upon exiting a `line` node, work out its length to update the link address, then write ASCII NULL at the end
* When no more lines, write two ASCII NULL's

## Detokenization

During detokenization, the syntax tree is not available, but the required parsing is very simple.  If there are no hex escapes, we have:

* If the link address is 0, stop, otherwise skip it
* Convert the 16-bit line number to an ASCII string followed by a space
* Map any negative ASCII byte to the token's lexeme enclosed by spaces
* Map any positive ASCII byte to the corresponding character
* Map the next ASCII NULL to whatever new line token is appropriate for the platform
* Repeat

If there are escapes things can be more complicated.  If all you want to do is account for embedded ASCII that would not normally appear in a string (like carriage returns), it is enough to replace those bytes unconditionally with the escapes.  If there might be escaped negative ASCII, it has to be distinguished from the tokens based on context.

## Issues with DATA Part 1

Bottom line up front: Applesoft's `READ` statement and tokenizer are inconsistent.  The parser is consistent with the `READ` statement.

The DATA statement is *ideally* thought of as an arbitrary sequence of characters that are uninterpreted until they are parsed by a READ statement.  The problem is, before this happens, the tokenizer must also intepret the statement, and the Applesoft tokenizer does not do this in a consistent way.  To see this, try the following program:

```bas
10 data a"b: print "hello"
20 data a"b": print "hello"
30 read a$: print a$
40 read b$: print b$
50 read c$: print c$
```

The output is:

```
hello
a"b
a"b"

?OUT OF DATA ERROR IN 50
```

First of all, notice `hello` is printed only once.  This is because the tokenizer and the execution parser both interpret the `PRINT` statement on line 10 as part of the `DATA` literal.  In contrast, the `READ A$` statement considers the `DATA` on line 10 to terminate with the colon, since only `a"b` was read into `a$`.

Lines 20-40 are straightforward, line 20 is interpreted consistently as two separate statements, so there is no problem.

The `OUT OF DATA` error on line 50 illustrates that the `: print "hello"` on line 10 is dead code: it is neither executed, nor processed by `READ` at any point.  The lack of either a syntax error or two `hello` strings in the output points to the same conclusion.

What the parser does is to treat the `DATA` statement the same way as `READ`.  Since there is no way to make this consistent, downstream tools should always give the user some warning under these conditions.  The condition that needs to be detected is a data literal with odd quote parity followed by a colon (e.g. `DATA a "b : HOME` is parsed as two statements by us and by `READ`, while it is parsed as one statement by the tokenizer and execution parser).

## Issues with DATA Part 2

There is another inconsistency with `READ` and the tokenizer pertaining to leading spaces.  To see this, enter this program:

```bas
10 data 1
20 read a$: print a$
```

When you `LIST` this there will be 2 spaces between `DATA` and `1`, because the detokenizer pads all tokens with spaces.  Now `LIST` line 10 and re-enter it using `ESC-D` to go up to the start of the line, and the right arrow to pass over all the characters before pressing `RETURN` (or `ENTER` on an emulator).  `LIST` it again and you should see that there is yet another space between `DATA` and `1`.  Each time you re-enter the line you will "unintentionally" add another space.  The reason is the tokenizer keeps leading spaces as part of the data.

Next `RUN` the program.  You will see that there are no leading spaces, i.e., `READ` discards all of them.

As above, the parser is consistent with `READ`, i.e., it will not include leading spaces in the data.

## Special Context Tokens

The parser will recognize and accept tokens that normally would not appear in a program, such as immediate mode tokens like `NEW`, or tokens that would normally be routed to DOS from a string, like `PR#`.  Downstream can easily detect these and display a warning or error message as appropriate.

## ONERR GOTO

The parser will accept statements following `ONERR GOTO` on the same line.  However, the Applesoft interpreter will ignore such statements.  Downstream should emit a warning if such trailing statements are detected.

Applesoft has some issues with the stack while handling an error.  As an example, the following program will not work as expected:

```bas
10 onerr goto 1000
20 i = 0: gosub 100: end

100 print i: i = i + 1: if i = 2 then return
110 err: rem deliberate syntax error
120 goto 100

1000 rem error handler
1010 if peek(222) = 16 then 100: rem syntax error
1020 print "error "; peek(222): rem other error
1030 end 
```

The output will be

```
0
1
error 22
```

Error 22 is `RETURN WITHOUT GOSUB`.  This error happens because the correct stack pointer is not setup until `RESUME` is encountered.  So if the error handler terminates with `GOTO` there can be a problem.  The problem is corrected by inserting `CALL -3288` at the start of the error handler.  The code at `-3288` is the last few instructions in the `RESUME` statement.  It sets the stack pointer to its value prior to the offending statement's execution and then goes to the statement following the one currently being executed. There is no problem in using both `CALL -3288` and `RESUME` in an error handler.  In particular, `RESUME` does not depend on the state of the stack pointer at all.

In earlier documentation, the suggestion was to use the following machine language subroutine to repair the stack:

```
*300: 68 a8 68 a6 df 9a 48 98 48 60
```

There is no need for this, `CALL -3288` has the same effect.

As a side note, the interpreter does not put anything on the stack as part of its internal error handling routine.  Any garbage left on the stack originates during processing of the offending statement.

One way for a language server to handle these issues is to follow the flow from `ONERR GOTO` to the first branch in the error handler.  If there is no `CALL` statement along the way emit a warning.