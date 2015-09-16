# Debug Functions in Hassium
In order to use the debug class you must do a ```use Debug;``` in your program

## Debug Class

### ```Dictionary Debug.localVariables()```
Returns a dictionary of strings that has the name and value of all the variables in the current local scope.
```
println(Debug.localVariables());
```

### ```Dictionary Debug.globalVariables()
Returns a dictionary of strings that has the name and value of all the variables in the global scope.
```
println(Debug.globalVariables());
```