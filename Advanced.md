# Advanced Parsing

## Embedded Characters

Applesoft programs that originate from a tokenized file can have unexpected characters in string literals or comments.  For example, a carriage return or line feed could be embedded in a comment in order to produce a certain effect when the user types `LIST`.  The recommended way to handle this is to replace such characters with hex escapes during detokenization.  For example, if some comment text is tokenized as `6e756d0d313233`, it should be detokenized as `num\x0d123`.  Here, `\x0d` is the hex escape for the carriage return.  The tokenizer similarly has to recognize the hex escapes and translate them back to embedded characters.

The parser itself is not aware of escape sequences, but this is fairly easy to handle downstream.  The only nodes where this should be needed are `str`, `comment_text`, and `data_str`.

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
* Convert the 16-bit line number to an ASCII string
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

First of all, notice `hello` is printed only once.  This is because the tokenizer interpreted the `PRINT` statement on line 10 as part of the `DATA` literal.  You can prove this to yourself by going to the monitor and examining the tokens (you will see the ASCII for `PRINT`, not the token).  In contrast, the `READ A$` statement considers the `DATA` on line 10 to terminate with the colon, since only `a"b` was read into `a$`.

Lines 20-40 are straightforward, line 20 is interpreted consistently as two separate statements, so there is no problem.

The `OUT OF DATA` error on line 50 illustrates that the `: print "hello"` on line 10 is essentially dead code: it is neither executed, nor processed by `READ` at any point.

What the parser does is to treat the `DATA` statement the same way as `READ`.  Since there is really no way to make this consistent, downstream tools should always give the user some warning under these conditions.  The condition that needs to be detected is a data literal with odd quote parity, followed by another statement on the same line.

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

