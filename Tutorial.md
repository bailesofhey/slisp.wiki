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

    ()
    >>>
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
    ()
    >>>
    ```

* Finally, unit tests can be an excellent source of documentation. You can peruse them by checking out the source.

## Comments
```lisp
>>> # this is a comment
>>>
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
* Update: ```++```, ```--```, ```+=```, ```-=```, ```*=```, ```/=```, ```%=```, ```!=```
* Update (Bitwise): ```&=```, ```|=```, ```^=```, ```~=```, ```<<=```, ```>>=```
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
>>>
```

Common float functions:
* Arithmetic: ```+```, ```-```, ```*```, ```/```, 
* Update: ```+=```, ```-=```, ```*=```, ```/=```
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
* Update: ```+=```
* Comparison: ```compare```, ```<```, ```<=```, ```==```, ```!=```, ```>=```, ```>```
* Indexing: ```at``` / ```nth```, ```substr```, ```first``` / ```front``` / ```head```, ```rest``` / ```tail```, ```last```
* Searching: ```contains```, ```find```, ```rfind```, ```startswith```, ```endswith```
* Manipulation: ```upper```, ```lower```, ```replace```, ```reverse```, ```trim``` 
* Coercion and Predicates: ```str```, ```str?```, ```empty?```
* Other: ```length``` 

## Variables

Variables are mutable and dynamically scoped (using set) or lexically scoped (using let).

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
```

## Complex Types

Current complex types are ```list``` and ```fn```.

## ```list```

List is a doubly linked heterogeneous list. In Lisp, both code and data are represented using lists - this design choice (homoiconicity) and the tools to take advantage of it (macros) are the source of lisp's power. We'll get to macros later (coming soon). 

```lisp
>>> (1 2 3)
(1 2 3)
>>> (list 1 2 3)
(1 2 3)
>>> '(1 2 3)
(1 2 3)
>>> (quote (1 2 3))
(1 2 3)
```

dotted lists are not supported

first, rest
length, take, skip
at, nth
reverse
(1 .. 10)

## ```fn``` - Functions

lambda, fn, def
higher order functions: apply, filter, map, reduce, zip, take, skip, any, all, 

## Evaluation, Looping, Etc.

quote, unquote
if, cond, switch, while
for, foreach
let
begin

## I/O

console i/o
print, display
prompt

file i/o

## Reflection

## Multiple Script Files
import
