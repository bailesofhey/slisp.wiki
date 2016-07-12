## Getting Started
* Download binary
  1. Extract to **some folder**
  1. Open command prompt to **some folder** and run slisp with no args to drop into REPL
    * Alternatively, you add **some folder** to your PATH and run slisp from any folder
* Download source
  1. Build Release using Visual Studio 2015
  1. (Optional) Run the unit tests (Google Test VS plugin is extremely useful)
  1. Open command prompt to x64\Release and run slisp with no args

## Command Line Args
```
> slisp --help

usage: slisp [option] [code | file] [arg] ...
Options and arguments:
-h   : help
-i   : run REPL after running code or file
file : program read from script file (e.g. script.slisp)
code : program passed in as string
```

| command line           | meaning                               |
| ---------------------- | ------------------------------------- |
| slisp                  | Run the REPL                          |
| slisp "(+ 1 2)"        | Run code and exit                     |
| slisp script.slisp     | Run script.slisp and exit             |
| slisp -i "(+ 1 2)"     | Run code and drop into REPL           |
| slisp -i script.slisp  | Run script.slisp and drop into REPL   |
| slisp script.slisp foo | Run script.slisp passing "foo" as arg |

Arguments passed to the script can be accessed via ```sys.args```
```lisp
>>> sys.args
("foo")
```

## Exiting the REPL
```lisp
>>> (quit)
```

## Getting Help
* All builtin functions are documented in help.xhtml
* From the REPL, you can get help on a particular function
    ```lisp
    >>> (help +)
    (+ .. values) -> value
    add each value and return result. all values must be same type which can be: int,
    float, str, list
    Example: (+ 2 3) => 5
    Example: (+ "a" "bc") => "abc"
    ```
    Like the api documentation, this will show the signature(s), description and examples

* You can also dump all possible functions
    ```lisp
    >>> (help)
    (! expression) -> bool
    (!= .. values) -> bool
    (% .. values) -> int
    ...
    (|= symbol value) -> value
    (|| .. expressions) -> bool
    (~ int) -> int
    ```

* Finally, unit tests can be an excellent source of documentation. You can peruse them by checking out the source.

## Comments
```lisp
>>> # this is a comment
```

## Primitive Types

The primitive types are: ```bool```, ```int```, ```float```, ```str```

## ```bool```
```bool``` can either be ```true``` or ```false```
```lisp
>>> true
true
>>> false
false
>>> (and true false)
false
>>> (&& true false)
false
>>> true and false 
false
```

Notes:
* ```and``` and ```&&``` are equivalent
* ```&``` is **bitwise and** which is **not** equivalent 
* What's with the last expression - infix and no enclosing parenthesis?
  * While in the REPL, if your expression fits on a single line you can omit the top level enclosing parens. This is called **implicit default sexp**. This syntactic sugar only works when the function you call has at least one arg  
      
      ```lisp
      >>> (and true true false)
      false
      >>> and true true false
      false
      >>> help
      <Function:help>
      ```
   
  * Slisp has support for calling functions in infix form

      ```lisp
      >>> (true and true and false)
      false
      ```

    * This was added to ease readability of certain expressions
    * Many builtin functions can be called using infix form
    * You can even register your own functions so that they can be called using infix form
      * See ```infix-register```
    * If you are offended by infix form used within a lisp you can
      * always call functions in prefix form (you are not required to use it) 
      * unregister every function from infix form
        * See ```infix-unregister```

Common ```bool``` functions
* Logical
  * ```and```, ```&&```
  * ```or```, ```||```
  * ```not```, ```!```
* Coercion and Test: ```bool```, ```bool?``` 

## ```int```

```int``` is a 64bit signed integer. 

```lisp
>>> 42
42
>>> -21
-21
```

```int```s can be entered in decimal, hexadecimal or binary
```lisp
>>> 0xc
12
>>> 0b1100
12
```

Standard comparison operators are supported: ```<```, ```<=```, ```==```, ```!=```, ```>=```, ```>```.
Note: ```==``` is for equality; ```=``` is for assignment.

```lisp
>>> 3 > 4
false
>>> (> 3 2 1 0)
true
```

Common ```int``` functions:
* Arithmetic: ```+```, ```-```, ```*```, ```/```
* Exponential: ```**```, ```pow```
* Base Conversion: ```bin```, ```hex```, ```dec``` 
* Aggregate: ```min```, ```max```
* Bitwise: ```|```, ```&```, ```^```, ```~```, ```<<```, ```>>```
* Manipulate: ```++```, ```--```, ```+=```, ```-=```, ```*=```, ```/=```, ```%=```, ```!=```
* Manipulate (Bitwise): ```&=```, ```|=```, ```^=```, ```~=```, ```<<=```, ```>>=```
* Coercion and Predicates: ```int```, ```int?```, ```zero?```, ```even?```, ```odd?```
* Other: ```%```, ```abs```, ```incr```, ```decr```

```lisp
>>> (* 1 2 3)
6
>>> 2 ** 3
8
>>> (even? 42)
true
>>> 1 << 10
1024
```

## ```float```

```float``` is a 64bit IEEE 754 floating point number.

```slisp
>>> 3.14
3.14
>>> # Scientific notation supported
>>> 1.123e14
112300000000000
>>> -6.022e-23
-6.0220000000000005e-23
>>>
>>> 22/7
Error: Parse Error: Unknown token: 22/7

>>> # Oops, that didn't work. Infix math needs whitespace
>>> 22 / 7
3
>>> # That parsed, but the result isn't a float because integer division was used
>>> 22 / 7.
Error: /: Expecting: int. Got: float
__default_sexp__: Failed to evaluate arg: 1

>>> # This trick works in other languages, but not this one (by design)
>>> 22. / 7.
3.1428571428571428
>>> # There we go
>>> (float 22) / (float 7)
3.1428571428571428
>>> # That works too
>>> PI
3.1415926535897931
>>> # constants PI and E are defined
```

In Slisp, there is no implicit conversion to bool, float, etc. If this is your intention you'll need to explicitly coerce the value into the type you expect.

```lisp
>>> PI + 1
Error: +: Expecting: float. Got: int
__default_sexp__: Failed to evaluate arg: 1

>>> PI + (float 1)
4.1415926535897931
>>> (int PI) + 1
4
```

Common float functions:
* Arithmetic: ```+```, ```-```, ```*```, ```/```, 
* Manipulate: ```+=```, ```-=```, ```*=```, ```/=```
* Exponentiation: ```**```, ```pow```, ```exp```, ```sqrt```, ```log```
* Comparison: ```<```, ```<=```, ```==```, ```!=```, ```>=```, ```>```
* Trig:
  * Regular: ```cos```, ```sin```, ```tan```
  * Arc: ```acos```, ```asin```, ```atan```, ```atan2```
  * Hyperbolic: ```sinh```, ```cosh```, ```tanh```
  * Arc Hyperbolic: ```acosh```, ```acosh```, ```atanh```
* Rounding: ```ceil```, ```floor```, ```round```
* Aggregation: ```min```, ```max```
* Coercion and Predicates: ```float```, ```float?```
* Constants: ```PI```, ```E```
* Other: ```abs```

## ```str``` - String

```str``` is a mutable string of ascii characters (Unicode coming soon).

```lisp
>>> "foo"
"foo"
>>> "foo" + "bar"
"foobar"
>>> (format "{0} is {1}" "john" 42)
"john is 42"
```

Common ```str``` functions
* Building: ```+```, ```format```, ```split```, ```join```
* Comparison: ```compare```, ```<```, ```<=```, ```==```, ```!=```, ```>=```, ```>```
* Indexing:
  * First element: ```first``` / ```front``` / ```head``` / ```car```
  * Last element: ```last``` / ```back```
  * Nth element: ```at``` / ```nth```
  * Elements After First: ```rest``` / ```tail``` / ```cdr```
  * Elements After Nth: ```substr```
* Searching: ```contains```, ```find```, ```rfind```, ```startswith```, ```endswith```
* Manipulate: ```+=```, ```upper```, ```lower```, ```replace```, ```reverse```, ```trim``` 
* Coercion and Predicates: ```str```, ```str?```, ```empty?```
* Other: ```length``` 

## Symbols - Variables

Variables are called ```symbols``` and are mutable and dynamically scoped (using set) or lexically scoped (using let).

```lisp
>>> (set n 42)
42
>>> (= s "hello")
"hello"
>>> f = 3.14 
3.14
>>> n += 1
43
>>> (+= s " world")
"hello world"
>>> (f += 2.0)
6.2800000000000002
>>>
>>> # unset a variable
>>> (unset n)
43
>>> n
Error: Interpreter: Unknown symbol: n
__default_sexp__: Failed to evaluate arg: 1

>>> # you can also lexically scope variables
>>> (let ((a 3) (b 4)) (+ a b))
7
>>> a
Error: Interpreter: Unknown symbol: a
__default_sexp__: Failed to evaluate arg: 1
```

Common ```symbol``` functions:
* Defining new symbols: ```set``` / ```=```, ```def```, ```let```
* Un-Define symbols: ```unset```
* Reflection: ```symbols```, ```type```
* Coercion and Test: ```symbol```, ```symbol?```

## ```quote``` and ```unquote``` - Evaluation Rules

Slisp, like all Lisps have the ability to prevent and force evaluation using ```quote``` and ```unquote```

```
>>> a
Error: Interpreter: Unknown symbol: a
__default_sexp__: Failed to evaluate arg: 1

>>> (quote a)
a
>>> 'a
a
>>> # using a single quote is shorthand
>>> (+ 1 2)
3
>>> '(+ 1 2)
(+ 1 2)
>>> (set expr '(+ 1 2))
(+ 1 2)
>>> expr
(+ 1 2)
>>> (unquote expr)
3
```

## Complex Types

Current complex types are ```list``` and ```fn```.

## ```list```

List is a doubly linked heterogeneous list. In Lisp, both code and data are represented using lists - this design choice (homoiconicity) and the tools to take advantage of it (macros) are the source of lisp's power. We'll get to macros later (coming soon). 

```lisp
>>> (list 1 2 3)
(1 2 3)
>>> '(1 2 3)
(1 2 3)
>>> (1 2 3)
(1 2 3)
```

Notes:
* There's couple interesting things going on in these examples
  * The ```list``` function evaluates all its arguments, while quoting the list does not.
    
      ```lisp
      >>> (list 0 (+ 1 2))
      (0 3)
      >>> '(0 (+ 1 2))
      (0 (+ 1 2))
      ```
  * The last example is syntactic sugar that's unique to Slisp - if an s-exp starts with a primitive (not a symbol) then it calls the ```list``` function. 
* While you can build up lists with ```cons```, and rip them apart with ```car``` and ```cdr```, this is not recommended:
  * Can be a hindrance to readability
  * Dotted lists are not supported

Common ```list``` functions:
* Building: ```list```, ```+```, ```cons```, ```range``` / ```..```, ```split```
* Indexing:
  * First element: ```first``` / ```front``` / ```head``` / ```car```
  * Last element: ```last``` / ```back```
  * Nth element: ```at``` / ```nth```
  * Elements After First: ```rest``` / ```tail``` / ```cdr```
  * Elements After Nth: ```skip```, ```take```
* Manipulate: ```+=```, ```reverse```
* Coercion and Predicates: ```list```, ```list?```, ```atom?```, ```empty?```
* Constants: ```nil``` / ```()```
* Other: ```length```

## ```fn``` - Functions

In Slisp, functions are first class objects.

```lisp
>>> (lambda (x) (+ x 2))
<Function>
>>> (fn (x) (+ x 2))
<Function>
>>> # fn is an alias for lambda
>>>
>>> (map (fn (x) (+ x 2)) (10 20 30))
(12 22 32)
>>>
>>> (set plusTwo (fn (x) (+ x 2)))
<Function>
>>> (def plusTwo (x) (+ x 2))
<Function>
>>> # def is shorthand for (set .. (fn ..))
>>>
>>> (map plusTwo (10 20 30))
(12 22 32)
>>>
>>> (apply + (1 .. 100))
5050
```

Slisp like other Lisps is uses prefix form to call functions. However, it can also use infix form if you tell it to for a particular function (see ```infix-register```). All of the arithmetic functions are automatically registered.

Common ```fn``` (higher order) functions:
* Building: ```fn``` / ```lambda```, ```def```
* Evaluation: ```apply```
* List sequencing: ```take```, ```skip```
* List transforms: ```filter```, ```map```, ```reduce```, ```zip```
* Predicates: ```fn?```, ```any```, ```all```

## Branching and Looping

Slisp has your standard control structures: ```if```, ```cond```, ```switch```.

```lisp
>>> a = 3
3
>>> (if (a > 0) "positive")
"positive"
>>> (if (a < 0) "negative" "positive")
"positive"
>>> (cond
...   ((a < 0) "negative")
...   ((a > 0) "positive")
...   (true "zero"))
"positive"
>>> (switch thing
...   ("sky" "blue")
...   ("banana" "yellow")
...   ("unknown color"))
"blue"
```

If you need multiple statements evaluating inside your ```if```, ```cond```, ```switch``` branch you'll use ```begin```. ```while``` loops are supported, and ```for``` is an alias for ```foreach```.

```lisp
>>> sum = 0
0
>>> (for num in (1 .. 100)
...   (sum += num))
5050
```

Summary of common branching and looping functions:
* Branching: ```if```, ```cond```, ```switch```, ```begin```
* Looping: ```for``` / ```foreach```, ```while```

## I/O

Console I/O isn't very developed at this stage. Use ```display``` to dump a value or symbol.
Use ```print``` is like display except it renders ```str``` without enclosing double quotes.
You can use ```format``` for ```str``` substitution, but alignment, padding and other format specifiers are not supported.
```prompt``` reads a line of text from stdin.

```lisp
>>> (def person.read ()
...   (list (prompt "name: ")
...         (prompt "age: ")))
<Function>
>>> (def person.print (p)
...   (let ((name (nth p 0))
...         (age  (nth p 1)))
...    (print (format "{name} is {age}"))))
<Function>
>>> (set js (person.read))
name: jon smith
age: 42
("jon smith" "42")
>>> (person.print js)
jon smith is 42
()
```

File I/O at this point is bare bones. You can check for the existence of a file, delete it, read all lines from a text based file, and create new (or overwrite) an existing text based file with lines of text.

Common I/O functions:
* ```str``` Formatting: ```format```
* Console I/O: ```display```, ```print```, ```prompt```
* File I/O: ```file.delete```, ```file.exists```, ```file.readlines```, ```file.writelines```

## Modules, Packages, Includes, Requires

There is currently no system yet for modules / packages. However, you can load external script files using ```import```

```lisp
>>> (import mylib)
()
>>> (say "hi")
hi
>>> # Assuming mylib.slisp defines the function "hi"
```

There's no concept of namespaces - effectively, ```import``` simply runs the external file with minimal output.

## Macros

Not yet implemented!

## Classes

Not yet implemented!