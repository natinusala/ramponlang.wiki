# Introduction

ramponlang works by redefining C++ symbols. When you write ramponlang, you just write very weird C++. That's all you need to know.

GitHub doesn't have syntax coloring for ramponlang yet, I'm sorry.

# Language specifications

## Data types
* Integers : `relatif`
* Unsigned integers : `naturel`
* Strings : `bavardage`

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
