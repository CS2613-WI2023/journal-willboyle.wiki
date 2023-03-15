## Syntax and Semantics

### Introduction

Racket is a general purpose programming language that is used for commercial projects and web applications. It was released in 1995. Racket is known to support multiples languages other than English such as Chinese, French, German, etc. Although it supports many spoken languages, Racket is not very popular due to other general purpose programming languages, such as Java, Python, and C++ being more powerful and well-known.

### Syntax 

Racket has a distinct syntax that uses parenthesis `()` as opposed to many other languages that use curly braces `{}`. For example, 

#### Variables
Racket variables can be defined using the distint Racket parenthesis `()`. Racket is a dynamic, but strongly typed language. Therefore, there are restrictions between converting between types. Below is an example of declaring a variable in Racket. Use the keyword `(declare )` to initialize a variable.

```racket
(define myNum 5) ;number declaration
(define myStr "hello") ;string declaration
```
To reassign a value to a variable, use the keyword `(set! )`

```racket
(set! myNum 2) ;number reassignment
(set! myStr "hi") ;string reassignment
```

#### Conditionals

Conditionals is another mechanism that Racket does differently from other programming languages. Where most languages use dedicated `if()`, `else if()`, and `else()` blocks, Racket uses one `(if())` block. The structure is shown below

```racket
(if(expression)
(then condition)
(else condition))
``` 

As shown, if the `if()` condition evaluates to `True`, the program will execute the code in the `(then condition)`, if the `if()` condition evaluates to `Fales`, the program will execute the code in the `(else condition)`

#### Functions
To define functions, use the syntax below

```racket
(define (myFunc param1 param2)
   ;function body
)
```

## References

[Racket Documentation](https://racket-lang.org/)