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
    add each value and return result. all values must be same type which can be: int, float,
    str, list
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
* Type functions
  * ```bool``` converts argument into a bool
  * ```bool?``` is value a bool? 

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
* Base conversion: ```bin```, ```hex```, ```dec```
* Predicates: ```zero?```, ```even?```, ```odd?```
* Aggregate: ```min```, ```max```
* Bitwise: ```|```, ```&```, ```^```, ```~```, ```<<```, ```>>```
* Variable arithmetic updates: ```++```, ```-```, ```+=```, ```-=```, ```*=```, ```/=```, ```%=```, ```!=```
* Variable bitwise update: ```&=```, ```|=```, ```^=```, ```~=```, ```<<=```, ```>>=```
* Conversion and test: ```int```, ```int?```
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

TODO - constants, etc.

In Slisp, there is no implicit conversion to bool, float, etc. If this is your intention you'll need to explicitly convert the value.

## ```str```

TODO

## Variables

set, unset
+=, ..

## ```Complex Types```

Current complex types are ```list``` and ```fn```.

## ```list```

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

## ```fn``` (Functions)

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
