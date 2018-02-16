# What are Contracts?

see [[Contracts-Overview]] and `Contract>>run:With:in:`

# API
The API is class sided and splits into 2 main parts:
### Installing/ Updating
#### `Contract>>updateOrInstallInvariant:onClass:`
Wrapps a Contract around every Method of the given class. Ignores already wrapped Methods to not delete their Pre- and Postconditions.
#### `Contract>>updateOrInstallPostCondition:onClass:selector:`  `Contract>>updateOrInstallPreCondition:onClass:selector:`
Install a Contract if the Method is not wrapped. Overrides the respective Condition.

### Removing
#### `Contract>>removeEmptyContractsOfClass:`
Removes the Invariant of the given class. Tests for every Contract if their Pre- and Postconditions are empty.If so removes them, because they don't provide any extra Behavior anymore.

#### `Contract(Instanced)>>uninstall`
Removes self and cuts any dependents to get garbage collected.