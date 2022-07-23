## Why Syntax Trees

Suppose you want to find the `print` token in a BASIC program.  You might naively try pattern matching against `print`.  But this would fail, if the program were, say,
```bas
10 print "print is tokenized as 186"
```
because of the `print` in the string literal. Next you write a regular expression that excludes quoted text. This works for the above, but not for a program like, say, 
```bas
10 print "print is tokenized as 186": rem print something about "print"
20 data print,186
```
Now you have to exclude comments and `DATA` statements as well.  Furthermore, when searching for string literals, do you want to include quoted text in comments?  Say you have accounted for all that, and someone comes with a program
```bas
10 let print = 3
20 print print
```
Now your algorithm reports there are 3 `print` tokens, when the programmer intended two of these as variable names.  Using `print` as a variable name is illegal, by the way, but the point is the parser should find the error.

The purpose of a syntax tree is to provide information about the content of an expression (in the broadest sense) in a way that does not require complex pattern matching.  In other words, if you have the syntax tree, you don't need to worry about any of the above.

## S-expressions

S-expressions are a way of writing a syntax tree in textual form.  The second example above yields the S-expression
```s
(source_file
  (line
    (linenum) (statement (tok_print) (str)) (statement (tok_rem) (comment_text)))
  (line
    (linenum) (statement (tok_data) (data_literal) (data_int))))
```
Containment of a bracket pair within another bracket pair indicates a child-parent relationship.  For example, since `(line...)` occurs inside the brackets associated with `(source_file...)`, `line` is a child of `source_file`.

Now consider the task of finding all the `print` tokens in the code.  Rather than pattern matching against the actual text, you search for the *node type* you want, in this case `tok_print`.  This search is a straightforward string comparison.  The perfect parser would allow you to find anything you need in this simple way.  Of course no parser is perfect, so you may need to use other information, such as looking at the node's parent type, to find what you want.