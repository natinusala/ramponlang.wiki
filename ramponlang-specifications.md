# Introduction

ramponlang works by redefining C++ symbols. When you write ramponlang, you just write very weird C++. That's all you need to know.

GitHub doesn't have syntax coloring for ramponlang yet, I'm sorry.

# The `ramponc` Compiler

ramponlang source files (`.ramponette`) are compiled by using the `ramponc` compiler : 

```
Usage : ramponc [ramponette] [compiler options]
```

The compiler options are the same as the `g++` compiler. Don't use the `-x` option as it will not work with ramponlang source code.

**Attention !** The ramponlang language and its specifications are stored in the `ramponnade` file ; `ramponc` will **NOT** work if this file is not available.

# The Rampon Standard Library

## Data types
* Integers : `relatif`
* Unsigned integers : `naturel`
* Strings : `bavardage`
* Booleans : `note` (`zero` or `un`)
* Doubles : `reel` 
* Characters : `lettre`

## Functions
* Print a message in `stdout` : `bavarder(bavardage format, ...) chut` (same usage as `printf`)
* Exit with error code `x` : `examen termine x questions repondues chut`
* Get the size of a variable : `taille (n) chut`

## Memory allocation
* Allocate and initialize an array with zeros : `interrogation difficile (num, size, size_t) chut`
* Free a previously allocated pointer : `appeler (liberer) sur (ptr) chut`

## Built-in values
* `certificat polynomial` : used as a `NULL` value for a pointer

# Language specifications

## Statements

Each statement should end with the keyword `chut` instead of a semicolon.

## Comments

Comments in ramponlang are using the same syntax as C++ comments.

## Code blocks

In C++, blocks of code are surrounded by brackets. In ramponlang, they are surrounded by the statements `vous sortez une feuille` and `faites passer les copies` : 

```
vous sortez une feuille
  //Some code
faites passer les copies
```
## C / C++ interoperability

C and C++ blocks can be used directly from ramponlang code by using the `vacances` keyword : 

```
vacances "C" vous sortez une feuille ... faites passer les copies
vacances "C++" vous sortez une feuille ... faites passer les copies
```

## Variables declaration

Variables are declared by using the `pour tout` (if the variable is not initialized directly) or `posons` (if the variable is initialized directly) statements, followed by the type and the name : 

```
pour tout relatif x chut
posons relatif y = 8 chut
```

## Main function

The main function is defined by the `se lever lundi pour huit heures` code block : 

```
se lever lundi pour huit heures vous sortez une feuille ... faites passer les copies
```

Arguments parameters are implicitly passed to the function : 
* `relatif competences` : arguments count, including the executable name
* `bavardage* prerequis` arguments values, including the executable name

## Function definition and execution

Functions are (almost) defined the same way than in C++ : 

```
definissons returnType functionName([pour tout arg1Type arg1Name et arg1Type arg1Name...]) vous sortez une feuille ... faites passer les copies
```

To return a value, use the `vous avez` statement : 

```
definissons relatif note(pour tout bavardage title et bavardage content) vous sortez une feuille 
  //Do something with title and content
  vous avez 0 chut 
faites passer les copies
```

If you don't want to return any value, use `copie vide` as a return type (and don't return anything).

To call a function, use the `interroger (function) avec ([params...])` statement : 

```
pour tout relatif maNote = interroger (note) avec ("Garbage" et "content") chut
```

## Operators

ramponlang uses the same operators as C++.

## Control structures

### Conditionnals

Code surrounded by a `supposons que (condition) vous sortez une feuille ... faites passer les copies` block will only be executed if the condition is met (equivalent to C++ `if`) :

```
//Prints "x equals 5"
pour tout relatif x = 5 chut

supposons que (x == 5) vous sortez une feuille
  bavarder("x equals 5\n") chut
faites passer les copies
```

You can append a `bon tant pis` block to any `supposons que` block : it will be executed if the condition is not met (equivalent to C++ `else`) : 

```
//Prints "x is not equals to 8"
pour tout relatif x = 5 chut

supposons que (x == 8) vous sortez une feuille
  bavarder("x equals 8\n") chut
faites passer les copies
bon tant pis vous sortez une feuille
  bavarder("x is not equals to 8") chut
faites passer les copies
```

You can chain `bon tant pis` and `supposons que` to check for multiple conditions : 
```
//Prints "x equals 12"
pour tout relatif x = 12 chut

supposons que (x == 8) vous sortez une feuille
  bavarder("x equals 8\n") chut
faites passer les copies
bon tant pis supposons que (x == 12) vous sortez une feuille
  bavarder("x equals 12\n") chut
faites passer les copies
bon tant pis vous sortez une feuille
  bavarder("x equals neither 8 or 12") chut
faites passer les copies
```

### Loops

You can repeat a block while a certain condition is met by using the statement `preuve de terminaison` : 
```
pour tout relatif x = 5 chut

preuve de terminaison (x < 10) vous sortez une feuille
  x++ chut
faites passer les copies
```

You can make a `for` loop by using the `visitons` statement : 
```
visitons (trappe relatif x = 0 en refermant quand x < 5 et en effectuant x++ pour chaque visite) vous sortez une feuille ... faites passer les copies
```