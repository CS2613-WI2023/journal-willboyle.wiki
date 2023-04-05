## Syntax and Semantics

### Statements
Matlab statements are executed one at a time, in sequence. Each statement should end with a semicolon (;) to suppress output to the console. If no semicolon is used, the statement will be outputted. See the following code snippits below:
```matlab
5 + 4;
```
The above code *will not* output anything.
```matlab
5 + 4
```
The above code *will* output the integer 9.

### Variables
Variables are created by assigning a value to them using the "=" sign. Matlab is case-sensitive, so "x" and "X" are different variables. There is no need to declare the variable type before the variable name, unlike in other languages such as Java. See the code below for examples of variable declaration.

```matlab
x = 5;
myStr = "hello world";
y = 10.5;
```
**Note**: Matlab also supports strings using single quotations `''` , however they are referred to as `Character Arrays`.

### Functions 
You can also define your own functions using the function keyword. See the snippit below from the [Matlab Documentation](https://www.mathworks.com/help/matlab/ref/function.html)

To declare a function:
```matlab
function ave = calculateAverage(x)
    ave = sum(x(:))/numel(x); 
end
```
To call the function:
```matlab
z = 1:99;
ave = calculateAverage(z)
```
Will output the following:
```matlab
ave =
    50
```

Matlab also has many built-in functions, such as sin, cos, exp, log, etc. This makes it great for math and statistics


### Control structures: 
Matlab has the usual control structures like if-else, for-loops, while-loops, and switch-case statements. In matlab, to close out loops and conditionals, you need to use the `end` keyword. See the code snippits below from the [Matlab Documentation](https://www.mathworks.com/help/matlab/ref/if.html) for each control structure.

If-Else blocks can declare as seen below:
```matlab
if expression
    statements
elseif expression
    statements
else
    statements
end
```

For loops by the following:
```matlab
for c = 1:ncols
    for r = 1:nrows
        
        if r == c
            A(r,c) = 2;
        elseif abs(r-c) == 1
            A(r,c) = -1;
        else
            A(r,c) = 0;
        end
        
    end
end
```
---
## Data Structures and Libraries

Matlab supports a large amount of data structures and libraries, some of which are shown below:

### Arrays
Matlab is optimized for working with matrices and arrays. You can create arrays using square brackets [ ] and separate the elements with commas or spaces. Matlab also supports multi-dimensional arrays, which can be used for storing images, audio signals, and other types of data. See the snippit below to declare an array
```matlab
a = [1 2 3 4];
b = [1,2,3,4];
```
**Reminder**: Arrays can be declared using spaces or commas

### Cell Arrays
Cell arrays are similar to regular arrays, but they can contain elements of different types and sizes. Cell arrays are often used for storing data of different types, such as text and numbers.

### Structures
Structures are a way of grouping related data together. Each element in a structure is called a field, and you can access the fields using dot notation (e.g. struct.field).

### Tables
Tables are a powerful data structure that can be used for working with tabular data. Tables are similar to spreadsheets, and they can contain columns of different types (e.g. numbers, text, and dates). Tables also support indexing and filtering operations, which can be used for data analysis.

Matlab also has a ton of libraries that help it gain more functionality. Some notable ones are noted below:
 
- Time Series: Matlab has a built-in library for working with time series data, which is commonly used in finance, economics, and other fields. The time series library provides functions for importing, filtering, and visualizing time series data.

- Signal processing: Matlab has a built-in library for working with signals, which includes functions for filtering, transforming, and analyzing signals. The signal processing library is commonly used in audio processing, image processing, and control systems engineering.

- Optimization: Matlab has a built-in library for optimization, which includes functions for solving linear and nonlinear optimization problems. The optimization library is commonly used in engineering, finance, and operations research.

- Statistics: Matlab has a built-in library for statistics, which includes functions for data analysis, hypothesis testing, and probability distributions. The statistics library is commonly used in scientific research, data analysis, and machine learning.
---
## Supported Paradigms
Although Matlab is typically known as a programming language for math, statisics, and engineering, it has a lot of supported paradigms that make it a fairly versatile language.

- Imperative programming: Imperative programming is a programming paradigm that focuses on describing the steps that the computer should take to solve a problem. Matlab supports imperative programming by using it to write scripts and functions that perform numerical computations and data analysis.

- Functional programming: Functional programming is a programming paradigm that emphasizes functions in the language. In Matlab, functional programming is used to write functions that manipulate data and perform operations on its data structures (such as arrays).

- Object-oriented programming: Object-oriented programming is a programming paradigm that focuses on grouping data and behavior into objects. In Matlab, object-oriented programming is used to write classes and objects that represent complex data structures and systems.

- Event-driven programming: Event-driven programming is a programming paradigm that responds to events, such as user inputs or system messages. Matlab uses event-driven programming to write GUI (Graphical User Interface) applications that respond to user inputs and events.

- Parallel programming: Parallel programming is a programming paradigm that involves executing multiple tasks simultaneously on multiple processors or cores. In Matlab, parallel programming is used to speed up computations by distributing the workload across multiple processors or cores.

By supporting all these programming paradigms, Matlab distinguishes itself as a premier language for mathematics, statistics, and engineering. Additionally, by supporting these, Matlab can be used to create powerful visuals for data analytics and science.

## Under the Hood

Under the hood, Matlab uses a just-in-time (JIT) compiler to optimize the performance of Matlab code. The JIT compiler generates machine code on the fly, which can significantly speed up the execution of loops and other computationally intensive operations. This means that Matlab is considered an interpreted language, rather than a compiled language.

Matlab uses an automatic memory allocation and deallocation system that is optimized for working with large arrays and matrices, further cementing itself as a powerful data analytics and science language. Because Matlab automatically controls memory, the user does not need to worry about memory management. However, this does mean that the programmer has less control overall.

Matlab also supports multi-threading, which allows Matlab code to take advantage of multiple processors and cores. The multi-threading system is used to parallelize operations such as matrix multiplication and other computationally intensive tasks.

Matlab also provides a wide range of built-in functions and libraries for numerical computing, data analysis, signal processing, and visualization. Many of these functions are implemented and integrated with C or C++. This integration with C and C++ provides high-performance implementations for common operations. 

---
### Sources
[Matlab Strings](https://www.mathworks.com/help/matlab/characters-and-strings.html)

[Matlab Functions](https://www.mathworks.com/help/matlab/ref/function.html)

[Matlab Conditionals](https://www.mathworks.com/help/matlab/ref/if.html)

[Matlab Supported Paradigms](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)

[Matlab Under The Hood](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)
