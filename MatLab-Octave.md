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

### Time Series
Matlab has a built-in library for working with time series data, which is commonly used in finance, economics, and other fields. The time series library provides functions for importing, filtering, and visualizing time series data.

### Signal processing
Matlab has a built-in library for working with signals, which includes functions for filtering, transforming, and analyzing signals. The signal processing library is commonly used in audio processing, image processing, and control systems engineering.

### Optimization
Matlab has a built-in library for optimization, which includes functions for solving linear and nonlinear optimization problems. The optimization library is commonly used in engineering, finance, and operations research.

### Statistics 
Matlab has a built-in library for statistics, which includes functions for data analysis, hypothesis testing, and probability distributions. The statistics library is commonly used in scientific research, data analysis, and machine learning.


### Sources
[Matlab Strings](https://www.mathworks.com/help/matlab/characters-and-strings.html)
[Matlab Functions](https://www.mathworks.com/help/matlab/ref/function.html)
[Matlab Conditionals](https://www.mathworks.com/help/matlab/ref/if.html)
