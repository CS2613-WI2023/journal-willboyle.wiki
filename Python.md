## Syntax and Semantics

As Python was originally created with the design philosophy of emphasizing code readability, it provides users with a simple syntax. The syntax is really simple and easy-to-learn.

An example of this is the use of indentation (or "whitespace"), rather than curly braces, which are commonly used in other programming languages.

Python variables can be declared and assigned using minimal keywords. Additionally, there is no need to specify a variables data type when declaring. See the example below. 

```
my_number = 0
my_name = "William"
my_last_name = 'Boyle'
```
Note: Python strings can be defined using either `''` or `""`


The example below shows how to write a simple python function. Note the use of whitespace rather than curly braces

```
def myFunction():
    print('hello')
```

Classes in python can also be written with very simple syntax. Methods within a class use the same syntax as function declaration (using the "def" keyword). The constructor uses the "__init__" name, rather than the classes name, in contrast to a language such as Java. Note the use of the keyword "self" in the methods. This is used to access the variables within the class.

```
class MyClass:
     name = ""
     def __init__(self, name):
          self.name = name
```

#### Useful Feature: F-String Literals

A useful feature that Python provides is the use of f-string literals. This functionality makes it easy to format strings with variables, eliminating the need for long, complex concatenations.

For example, the snippit of code below
```
name = 'Will'
print(f'Hello, my name is {name}')
```
Output: `>>> Hello, my name is Will`

This also supports the use of multiple variables, as shown below
```
greeting = 'Howdy'
name = 'Will Boyle'
print(f'{greeting}, my name is {name}')
```
Output: `>>> Howdy, my name is Will Boyle`

---

## Data Structures and Libraries

Python features a massive collection of data types, data structures, and libraries. This is due to the fact that Python can be used for many different projects ranging from Web Development, to Statistical Analysis. Below is a list of a few Python data types.

#### Numeric Data Types
- **int**: integer data type. Represents whole numbers
- **float**: floating point data type. Used for decimal numbers
- **complex**: used to represent complex numbers

#### String Data Types
- **str**: used to represent strings

#### Boolean types
- **bool**: standard boolean type, just like in other languages. True and False must be capitalized

#### Data Structures
- **list**: similar to arrays found in other languages, but can store multiple different data types within it. Uses `[]` to surround data and `,` to seperate data within it.
- **tuple**: similar to a list, but is immutable. This means that the data within the tuple cannot be changed once it's created. Uses `()` and `,`
- **dict**: unordered sequence of data using the key-value pair form. Similar to maps and hash tables in other languages. Uses `{key1:value1, key2:value2}` form 
- **set**: an unordered collection of unique objects. Set operations can be applied on Python sets (union, intersection, difference). Uses `{}` and `,`

### Libraries

Python provides an excellent standard library, as well many powerful external libraries which can be used for a wide array of usecases.

- **Standard Library**: The Python build in library has many features such as data types, I/O, exceptions, functions, and classes. More on the standard library here: [Python Standard Library](https://docs.python.org/3/library/)
- **Matplotlib**: A library used for data analyzing, and plotting numerical values on all sorts of graphs. Heavily used in data analysis and data science
- **Pandas**: A library that provides many useful functions for data analysis and data science. Can put data into many different types of data structures and be used for analysis. Essential for data science and analysis
- **Requests**: Used to send HTTP requests, add headers, and form data using Python code
- **NumPy**: Has advanced math functions used for scientific computing
- **BeautifulSoup**: Used to scrape data from XML and HTML files
- **PyGame**: A simple game library that can be used to create small video games using Python

A list of more Python libraries can be found [here](https://data-flair.training/blogs/python-libraries/)

---

## Supported Paradigms

Python is a strongly typed language. This means that variables that are declared in Python have a type, and this type matters when performing operations on said variable.

Python is also a dynamically typed language. This means that Python variable types are determined at runtime, rather than at compile time.

Python also supports the following programming paradigms:
- imperative
- functional
- procedural
- object-oriented

In regards to object oriented programming, Python also supports polymorphism, inheritence, and multiple inheritence, making it a powerful language for object oriented programming.

Python is neither pass by reference nor pass by value, but it uses it's own convention called "Pass by Object Reference". Simply put, if an immutable object such as whole numbers, strings, or tuples get passed into a function, it acts like "Pass by Value". However, if a mutable object such as a list is passed to a function, it acts like "Pass by Reference".

Example of a scenario similar to pass by value
```
string = "Will"
 
 
def test(string):
     
    string = "William Boyle"
    print("Inside the Function:", string)
     
test(string)
print("Outside the Function:", string)
```
Output
```
Inside the Function: William Boyle
Outside the Function: Will
```

Below is an example of a scenario similar to pass by reference
```
def add_to_list(example_list):
    example_list.append(10)
    print("Inside the Function", example_list)
 
test_list = [1,2,3,4]
 
add_more(mylist)
print("Outside the Function:", test_list)
```
Output
```
Inside the Function: [1,2,3,4,10]
Outside the Function: [1,2,3,4,10]
```
- Note: since the list is a mutable object, it was treated like a pass by reference, and its contents in and outside the function were modified.

---

## Under the Hood

Python is both a scripting language, as well as a programming language since it has both an interpreter and a compiler. 

Python source code is converted into bytecode, which is then executed by the Python virtual machine. Thus, Python isn't built and linked together like other programming languages such as C.

Memory management is handled automatically by Python. This makes it simple for developers as they do not need to worry about managing memory themselves. However, this means that developers do not have complete control over memory that other programming languages have such as C and C++.

Since Python was primarly written in C, it provides native support for interfacing with C applications. Furthermore, Python also has additional ways where developers can interface with other languages such as Java, C++, Go, Rust, etc.

---

## References

[Python Data Types](https://www.digitalocean.com/community/tutorials/python-data-types)

[Python Data Structures](https://www.geeksforgeeks.org/inbuilt-data-structures-python/)

[Supported Paradigms](https://opensource.com/article/19/10/python-programming-paradigms#:~:text=Python%20supports%20four%20main%20programming,procedural%2C%20and%20object%2Doriented.)

[Pass By Reference vs Value](https://www.geeksforgeeks.org/pass-by-reference-vs-value-in-python/)

[How Python is Interpreted](https://www.sciencedirect.com/topics/computer-science/interpreted-language#:~:text=Python%20is%20an%20interpreted%20language,like%20code%20for%20these%20languages.)

[Memory Management in Python](https://www.honeybadger.io/blog/memory-management-in-python/#:~:text=The%20programmer%20has%20to%20manually,allocation%20and%20deallocation%20of%20memory.)

[Python Interfacing with Other Languages](https://www.appventurez.com/blog/python-integrations#:~:text=How%20Does%20Python%20Integrate%20With%20Other%20Technologies%3F,is%20its%20%E2%80%9Cglue%20language%E2%80%9D.)