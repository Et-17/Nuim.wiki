Nuim is an interpreted functional language with no parenthesis, ever. It uses the Reverse Polish Notation, originally designed for math formulas, to computer programming.

## Reverse Polish Notation

Traditionally, when we write math we write it with the operator in the middle of the two operands, e.g. `1 + 2`. This is called inline notation. Sometimes, you want to evaluate one part of a formula before another, which will require you to surround the section you want evaluated first with parenthesis, e.g. `1 + (2 + 3)`. This works fine, but it can become pretty confusing when you have a bunch of parenthesis, e.g. `1 + (2 + (3 + (4 + (5 + (6 + (7 + (8 + (9 + 0))))))))`. However, we don't *have* to use inline notation. Instead, we can use something like RPN, which puts the operator at the end of the two operands, such as `1 2 +`. In order to evaluate more complex expressions, we establish a stack. Whenever we read a literal, we push it to the stack. Whenever we read an operator, we apply it to the two literal on the top of the stack, and push the result back to the stack. Using this concept, we can write complex expressions without any parenthesis, e.g. `1 2 3 4 5 6 7 8 9 0 + + + + + + + +`. In order to apply this to a functional computer programming language, we push every token that doesn't end with a `$` to the stack, and use tokens that end with a `$` to evaluate elements on the top of the stack, in the same fashion as in RPN. We can also use `$` by itself to pop the top element, and then use it to evaluate elements on the top of the stack, just like before. For example, the expression `1 2 +$`.

## Function Definition

Function definition follows much in the same vein as Haskell. Definitions take at least 2 logical lines, but can take more. On the first line, you write the type signature of the function, and then on the following lines you write the actual functions. For example,
```
add : int -> int => int;
add x y = x succ$ y pred$ add$
add x 0 = x;
```
The type signature, the first line, has three sections: the function name, the arguments, and the return type. You start with the function name, followed by whitespace and a `:`.  YOu then move on to the arguments types, which are seperated by `->`. The argument types are followed by a `=>` and then the return type. As usual, each logical line is ended by a `;`.