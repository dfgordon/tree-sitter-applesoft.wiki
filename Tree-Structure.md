# Syntax Tree Structure

## Example Convention

When giving an example, we will display a snip of BASIC code, followed by an S-expression, where the S-expression represents the branch of the syntax tree corresponding to the preceding code.  An "example of an example" is

```bas
10 REM example of example
```

```scheme
(line (linenum) (statement (tok_rem) (comment_text)))
```

## Tip

The parsing unit tests can be used as a reference.  The unit tests are found in the repository at [tree-sitter-applesoft/test/corpus](https://github.com/dfgordon/tree-sitter-applesoft/tree/main/test/corpus).  These show complete syntax trees, as opposed to detached sub-trees.

## White Space

The parser treats white space the same as the original Applesoft line entry tokenizer.  This means spaces can appear anywhere, even in the middle of keywords.  On the other hand, tabs are not allowed except in certain literal expressions.

*When processing the actual text of a syntax node, you will probably want to first trim the spaces*.

## Error Nodes

If there is a syntax error, the parser will produce an error node.  The range of the error node should fall within the line where the error occurs.  The node type should not be used to detect error nodes, instead use the error detection function provided by the Tree-sitter API.

*In the following, the possibility of error nodes anywhere in the syntax tree is understood*.

## Root Nodes

The root node of every Applesoft program is `source_file`, which is always a sequence of `line` nodes.  Blank lines are allowed, but will not appear in the syntax tree.  The parser accepts any mixture of `LF` or `CRLF` line separators.  Line separators do not appear in the syntax tree.  The highest level S-expression is therefore

```scheme
(source_file (line...) (line...) ...)
```

where ellipses denote that additional child nodes are possible.  The first child of `line` is always `linenum` (line number).  Subsequent *named* children of `line` are either `statement` or `terminal_statement`.  If there is a `terminal_statement` it will always be last, and will always end with a `terminal_str`.  For a line we have

```scheme
(line (linenum) (statement...) (statement...) ...)
```

The statement separator `:` is also a child of `line`, but it is an *anonymous* node.  The API allows you to skip over anonymous nodes, if desired.

## Statement Nodes

The children of a `statement` node are keywords, operators, expressions, and line numbers, with the particulars depending heavily on the specific statement.  Trivial root expression nodes are hidden to minimize the branching in the tree.  Consider the following example: 

```bas
PRINT "hello"
```
```scheme
(statement (tok_print) (str))
```

Technically `(str)` is a trivial expression, the parser is merely hiding the wrapper. A detail to be aware of is that when the string is unterminated (which is allowed if it ends the line), the syntax nodes are different:

```bas
PRINT "hello
```
```scheme
(terminal_statement (tok_print) (terminal_str))
```

If a synonym is used, such as `?` in place of `PRINT`, it makes no difference to the syntax tree.

Separators within statements, such as `;` or `,` are typically anonymous nodes.  For example,

```bas
INPUT "Enter password: ";P$
```
```scheme
(statement (tok_input) (str) (var_str (name_str)))
```

## Line Number References

It is important to realize that in Applesoft, the reference to a line number is not an expression.  For example

```bas
GOTO 10
```
```scheme
(statement (tok_goto) (linenum))
```

does not reference an `(int)`, but instead a `(linenum)`.  Branching to a line number calculated by an expression or contained in a variable is not allowed.  All branching statements have this characteristic.

## Assignment Nodes

Assignment nodes are an only child of `statement`.  For example

```bas
A$ = "hello"
```
```scheme
(statement (assignment (var_str (name_str)) (tok_eq) (str)))
```

or

```bas
LET A$ = "hello"
```
```scheme
(statement (assignment (tok_let) (var_str (name_str)) (tok_eq) (str)))
```

## Token Nodes

Certain childless nodes are prefixed with `tok_` in reference to the fact that they are tokenized in the Apple ][ memory.  These include keywords like `PRINT`, `GOSUB`, etc., and operators like `=`, `+`, `*`, etc..  Function names like `CHR$` or `TAB(` are also tokens.  Notice that the left parenthesis is sometimes, but not always, included as part of the token.  A node should be tokenized if and only if it has the `tok_` prefix.

## Expression Nodes

Expressions will work out to one of the following node types:

* literals `real`, `int`, `str`
* function calls `fcall`, `sfcall`
* unary expression `unary_aexpr`
* binary expression `binary_aexpr`, `binary_sexpr`
* variable `var_real`, `var_int`, `var_str`

General expressions are a sub-tree composed of these.  For example,
```bas
X+1
```
```scheme
(binary_aexpr (var_real (name_real)) (tok_plus) (int))
```

The parser accounts for operator precedence, for example
```bas
A + B*C
```
```scheme
(binary_aexpr
    (var_real (name_real))
    (tok_plus)
    (binary_aexpr
        (var_real (name_real))
        (tok_times)
        (var_real (name_real))))
```

Containment of the multiplication within the sum means the multiplication goes first.  An example of a unary expression is

```bas
NOT X
```
```scheme
(unary_aexpr (tok_not) (var_real (name_real)))
```

An example of a string expression is

```bas
A$ + B$ <> C$
```
```scheme
(binary_aexpr
    (binary_sexpr
        (var_str (name_str))
        (tok_plus)
        (var_str (name_str)))
    (tok_less) (tok_gtr)
    (var_str (name_str)))
```

Notice the comparison operator produces a number (0 or 1), and so is considered an arithmetic expression (`aexpr`), while the concatenation produces a string, and so is considered a string expression (`sexpr`).

## Variable Nodes

Variable node types are prefixed with `var_`.  There are three types, `var_real`, `var_int`, and `var_str`.  The number of child nodes depends on whether the variable is an array or not.  For scalar (non-array) variables, there is only one child type, the name of the variable.  For array variables, there will also be a `subscript` node.  For example

```bas
X
```
```scheme
(var_real (name_real))
```

or

```bas
X(1,0)
```
```scheme
(var_real (name_real) (subscript (int) (int)))
```

Notice that the text of the `name_real` node will be `X` in either case, whereas the text of the `var_real` node will be `X` in one case and `X(1,0)` in the other.  The children of the `subscript` node are simple literals in this example, but in general can be any complicated expression.

In the case of strings or integers, the `$` or `%` suffix will be included with `name_str` or `name_int` nodes, respectively.

## Functions

The child nodes of built-in functions are the function's token, and one or more expressions.  For example,

```bas
EXP(X)
```
```scheme
(fcall (tok_exp) (var_real (name_real)))
```

Functions that result in a string have the type `sfcall` instead of `fcall`.  For example,

```bas
LEFT$(A$,1)
```
```scheme
(sfcall (tok_left) (var_str (name_str)) (int))
```

The parenthesis and commas are anonymous nodes.  User defined functions have a definition syntax and a reference syntax.  An example of a definition is

```bas
DEF FN Y(X) = X^2
```
```scheme
(statement (tok_def) (tok_fn) (name_fn) (var_real (name_real))
    (tok-eq)
    (binary_aexpr
        (var_real (name_real))
        (tok_pow)
        (int)))
```

An example of a reference is

```bas
FN Y(2)
```
```scheme
(fcall (tok_fn) (name_fn) (int))
```

## Literals

The parser recognizes three kinds of literals: real numbers, integer numbers, and strings.  Applesoft treats all numbers as reals, so the distinction between reals and integers is only interesting for code analysis (such as detecting a fractional number where one is not expected).  Examples are as follows:

```bas
0
```
```scheme
(int)
```
```bas
1.0
```
```scheme
(real)
```
```bas
-1.0
```
```scheme
(unary_aexpr (tok_minus) (real))
```
```bas
"hello"
```
```scheme
(str)
```

Two important points:

* the sign is never part of the literal, it must be obtained from the parent expression (perhaps unary)
* literals appearing in `DATA` statements are treated differently (see below)

## Special Statement Nodes

There are some nodes that are only used in specific statements, namely the `DATA`, `DIM`, and `REM` statements.  For the `DATA` statement we have

```bas
0
```
```scheme
(data_int)
```
```bas
E
```
```scheme
(data_real)
```
```bas
"hello"
```
```scheme
(data_str)
```
```
hello
```
```scheme
(data_literal)
```

Note that `E` can be interpreted as `(data_real)`, but not `(real)`, which is one reason for the distinction.

For the `DIM` statement we have

```bas
X(5)
```
```scheme
(dim_item (var_real (name_real) (subscript (int))))
```
```bas
X%(5)
```
```scheme
(dim_item (var_int (name_int) (subscript (int))))
```
```bas
X$(5)
```
```scheme
(dim_item (var_str (name_str) (subscript (int))))
```

For the `REM` statement we have

```
any text
```
```scheme
(comment_text)
```