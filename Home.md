# Welcome to the YeetLang wiki!


**Yeetlang** is a modern low level strict typed assembly-like interpreted single threaded extendable programming language

***

Yeetlang is programming language created by [TymianekPL](https://github.com/TymianekPL) in 2022.
It uses dll libraries written in C as extension to the language. It has only 2 data types, string and integer

It is looking like "modern" assembly. It has only 14 keywords, and it's easy to learn. It is really weird programming language

# Getting started

## Hello world

```yeet
set PRINT, "Hello World!" // Sets PRINT (or 8) address to "Hello World!"
invoke // "invokes" the statement.
```

## `set`

`set` is instruction to set address to value, usage: set *address*, *value*

### Parameters: 
 * address: Target address
 * value: address, label, variable or string

Example:

```yeet
set PRINT, "Hello"
```

## invoke

`invoke` is instruction that clears addresses and searches for implementation to them, usage: `invoke [0|keep]`

Example:
```yeet
invoke
```

### Parameters:

 * [0|keep]: if set, instruction won't clear addresses

## label


`label` is instruction that creates "alias" for address, usage: label *name*, *address*

Example: 
```yeet
label TEST, 102030
```

### Parameters:
 * name: Name of label
 * address: Target address

***

## Learn syntax on [keywords](keywords) page or see [full documentation](docs)