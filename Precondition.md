# What is a Precondition?
A Precondition is the part of a Contract, which defines the correct parameter for a proper method execution. A Precondition is a Block with the arguments as parameter. A Precondition is stored in its Contract.

# Examples
### String input and debug
```Smalltalk
Object>>workWith: aString

[:args | |param|
    param := args first.
    param assert: param isString]

```