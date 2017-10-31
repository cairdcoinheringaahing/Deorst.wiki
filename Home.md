Welcome to the Deorst wiki!

Deorst (as you can tell from the name) is all about sorting, including the source code.

Each line in the source code must be sorted lexicographically,  and the stack is sorted whenever something is pushed to it.

For example:

    #E_)

With the inputs `3` and `1` will print

    [1.0, 3.0]
    [1.0, 2.0]
    [1.0, 1.0]
    [0.0, 1.0]

Which, as you can see, swaps the elements in the stack once they get too lower than the other. And how does that work?

    #    - While...
     E_  -   Print the stack
       ) -   Decrement

Commands can also be optionally followed by a hexadecimal number (`0-9a-f`), which determines which element in the stack to apply the command to.

Pages of commands:

### [Normal commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Normal-Commands)

### [Boolean commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Boolean-Commands)

### [Sort commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Sort-Commands)

### [Mapping commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Mapping-Commands)

### [Filter commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Filter-Commands)

### [Regex commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Regex-Commands)

### [Datetime commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Datetime-Commands)

### [Extension commands](https://github.com/cairdcoinheringaahing/Deorst/wiki/Extension-Commands)