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
Functions can be called/executed using the following syntax:
```racket
(myFunc 2 5)
```

#### Useful Feature: Multilingual Offerings
Racket supports multiple human languages, which makes it unique amongst the programming language world. This makes the language accessible to people worldwide. Below is an exerpt from the Racket website showcases the diverse language support.

```racket
#lang racket/gui

([define](http://docs.racket-lang.org/reference/define.html#(form._((lib._racket/private/base..rkt)._define))) my-language 'English)

([define](http://docs.racket-lang.org/reference/define.html#(form._((lib._racket/private/base..rkt)._define))) translations
  #hash([Chinese . "你好 世界"]
        [English . "Hello world"]
        [French . "Bonjour le monde"]
        [German . "Hallo Welt"]
        [Greek . "Γειά σου, κόσμε"]
        [Portuguese . "Olá mundo"]
        [Spanish . "Hola mundo"]
        [Thai . "สวัสดีชาวโลก"]
        [Turkish . "Merhaba Dünya"]))
```

## Data Structures and Libraries
Racket has a large collection of data types and data structures, alongside a decent amount of libraries (primarily built-in)

### Data Types
Below is a list of data types provided by Racket:
| Data Types         |
|--------------------|
| Booleans           |
| Numbers            |
| Characters         |
| Strings            |
| Bytes              |
| Symbols            |
| Keywords           |
| Pairs and Lists    |
| Vectors            |
| Hash Tables        |
| Boxes              |
| Void and Undefined |

### Data Structures
Racket features the following data structures:

| Data Structure   |
|------------------|
| Pair             |
| List             |
| Hash Table       |
| Association List |
| Vector           |
| Structure Type   |

Additionally, Racket features some more complex data structures using its own `DATA` library:

| Data Structure                  |
|---------------------------------|
| Imperative Queues               |
| Growable Vectors                |
| Orders and Ordered Dictionaries |
| Splay Trees                     |
| Skip Lists                      |
| Interval Maps                   |
| Binary Heaps                    |
| Integer Sets                    |
| Bit Vectors                     |
| Union-Find                      |
| Enumerations                    |

### Libraries
Racket primarily relies on its built-in standard Racket library, however it features a couple more libraries that can make the language more powerful:
- racket/draw: for basic drawing capabilities
- racket/gui: for basic GUI widgets such as windows and buttons
- pict: used for creading slide presentations with slideshow
- sgl: provides OpenGL for 3D graphics

Racket also has the **Racket Foreign Interface** that describes tools for using Racket to access libraries used by other C programs

## References

[Racket Documentation](https://racket-lang.org/)
[Learn X in Y](https://learnxinyminutes.com/docs/racket/)
[Racket Data Types](https://docs.racket-lang.org/guide/datatypes.html)
[Additional Data Structures](https://docs.racket-lang.org/data/index.html)