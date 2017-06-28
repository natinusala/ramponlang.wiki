# Introduction

ramponlang works by redefining C++ symbols. When you write ramponlang, you just write very weird C++. That's all you need to know.

GitHub doesn't have syntax coloring for ramponlang yet, I'm sorry.

# The ramponlang Standard Librairy

## Data types
* Integers : `relatif`
* Unsigned integers : `naturel`
* Strings : `bavardage`

## Functions
* Print a message in `stdout` : `bavarder(bavardage format, ...) chut` (same usage as `printf`)
* Exit with error code `x` : `examen termine x questions repondues chut`

# Language specifications

## Funny details

* Each statement should end with the keyword `chut` instead of a semicolon

## Comments

Comments in ramponlang are using the same syntax as C++ comments.

## C / C++ interoperability

C and C++ blocks can be called directly from ramponlang code by using the `vacances` keyword : 

```
vacances "C" {...}
vacances "C++" {...}
```

## Main function

The main function is defined with : 

```
se lever lundi pour huit heures {...}
```

Arguments parameters are implicitly passed to the function : 
* `relatif argc` : arguments count, including the executable name
* `bavardage* argv` arguments values, including the executable name

## Function definition and execution

Functions are defined the same way than in C++ : 

```
returnType functionName([argType argName...]) {...}
```

To return a value, use the `vous avez` statement : 

```
relatif note(relatif parametre) 
{ 
  //Do something with parametre
  vous avez 0 chut 
}
```

If you don't want to return any value, use `zero` as a return type (and don't return anything).

To call a function, use the `interroger (function) avec ([params...])` statement : 

```
relatif maNote = interroger (note) avec (8) chut
```

## Operators

ramponlang uses the same operators as C++.

## Control structures

### Conditionnals

Code surrounded by a `supposons que (condition) {...}` block will only be executed if the condition is met (equivalent to C++ `if`) :

```
//Prints "x equals 5"
relatif x = 5 chut

supposons que (x == 5) 
{
  bavarder("x equals 5\n") chut
}
```

You can append a `bon tant pis` block to any `supposons que` block : it will be executed if the condition is not met (equivalent to C++ `else`) : 

```
//Prints "x is not equals to 8"
relatif x = 5 chut

supposons que (x == 8) 
{
  bavarder("x equals 8\n") chut
}
bon tant pis
{
  bavarder("x is not equals to 8") chut
}
```

You can chain `bon tant pis` and `supposons que` to check for multiple conditions : 
```
//Prints "x equals 12"
relatif x = 12 chut

supposons que (x == 8) 
{
  bavarder("x equals 8\n") chut
}
bon tant pis supposons que (x == 12) 
{
  bavarder("x equals 12\n") chut
}
bon tant pis
{
  bavarder("x equals neither 8 or 12") chut
}
```