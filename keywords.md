# Keywords - yeetlang wiki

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