# What is an Invariant?
The Invariant is a Block, that testifies the correct state for all Objects a a Class. The Block is called with the Object itself as parameter. All Invariants are stored global in the [[InvariantManager]]. It's the developers choice what happens on a corrupted Object state.

# Examples
### Debug
```Smalltalk
[ :obj | obj assert: obj hasValidState.]
```

### Ignore and log
```Smalltalk
[ :obj | obj hasValidState ifFalse: 
                [obj logger log: 'Corrupt Objectstate of ', obj printString]]
```

### Fallback then debug
```Smalltalk
[ :obj | obj hasValidState ifFalse:
                [obj := obj repair.
                 obj assert: obj hasValidState]]
```
