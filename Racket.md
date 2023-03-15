
## Syntax and semantics:
Racket uses '()' to denote all definitions and function calls. everything in racket is a function or a value.

Defining a function: use the key word 'define' inside parentheses followed by the function name in parentheses with the parameters then the function body before the final closing parenthesis.

 Example:

     (define (mysquarefunciton varin)

        ;do things to varin

        (* var var)

     )

Defining a variable:

Defining a variable is alot like defining a function but without the inner parentheses.

Example:
(define val 0)

in this case we have defined val as zero.

to change the defined value we can use: (set! val newVal) replacing 'newval' with the desired new value.

Racket uses whitespace to denote seperation between functions instead of a semicolon.

## Data Structures and Libraries:
There are many libraries that come with racket that can be chosen and provide unique operations with the larger language. It is set up so they act as a sub language within racket. you start each racket program with #lang then specify the sublanguage to be used:

The slideshow library is useful in racket to show pictures, shapes, text, display screens and more.
![image](https://user-images.githubusercontent.com/60271478/225177735-d9f09c09-b99d-497f-b06e-941476476c7b.png)

#lang racket is the standard racket language

In racket you can call "(require math)" to gain access to the math package with function like factorial.

many other packages can be included with the same "(require)" syntax

Popular data structures in racket are lists, lists are denoted with either the (list ) function or "'()" an apostrophe in front of parentheses containing space separated values in the list.

![image](https://user-images.githubusercontent.com/60271478/225178064-b574f3b6-dbd9-4fbd-a607-d46fd208192c.png)
 
## Supported Paradigms:
Racket is primarily a functional language but it can be configured in a number of ways to support multiple Paradigms depending on the sub language specified. This can include object oriented, imperative, logic, meta, modular, reflective. Racket is so diverse because it is sometimes used in programming language development so it must be diverse enough to create other programming languages within its self.

## Under the Hood:
Racket programs and expressions are compiled automatically and on-the-fly.(Racket docs) This means that racket is a just in time compiled language where the programmer facing code gets compiled into byte code as they are typing it and then the byte code is further compiled into machine code at run time to improve performance. 


### Relevant links used:
https://docs.racket-lang.org/reference/if.html
https://docs.racket-lang.org/guide/define.html
https://beautifulracket.com/explainer/identifiers.html
https://docs.racket-lang.org/pict/Basic_Pict_Constructors.html#%28def._%28%28lib._pict%2Fmain..rkt%29._filled-rectangle%29%29
https://docs.racket-lang.org/reference/match.html
https://docs.racket-lang.org/reference/strings.html
https://docs.racket-lang.org/guide/set_.html
https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html
https://beautifulracket.com/explainer/lists.html
https://docs.racket-lang.org/reference/Writing.html
https://stackoverflow.com/questions/10863192/why-is-one-armed-if-missing-from-racket
https://stackoverflow.com/questions/19379049/converting-string-to-integer-in-scheme
https://docs.racket-lang.org/pict/More_Pict_Constructors.html
https://en.wikipedia.org/wiki/Racket_(programming_language)
