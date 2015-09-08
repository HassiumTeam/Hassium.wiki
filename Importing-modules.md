# Importing modules
## Importing built-in libraries
The following libraries are currently available : 
- ```io```
    - ```File```
    - ```Directory```
    - ```Path```
- ```math```
    - ```Math```

You can import them using the following syntax : 
```go
import io;
import math;
```
Then their classes will be available in the global namespace : 
```go
import io;
func main()
{
    File.Delete("path/to/my/file");
}
```
## Importing Hassium modules
Take this module called myModule.has :
```go
func abc()
{
    return "abc";
}
def = 5;
```
You can import it like this :
```go
import "myModule.has";
```
or like this :
```go
import "myModule.has" as myModule;
```
With the first syntax, all of the members of the module will be put in the global namespace.
```go
import "myModule.has";
println(abc());
println(def);
```
With the second syntax, it puts the contents of the module into a variable called myModule, so it doesn't go in the global namespace and you can use it like this :
```go
import "myModule.has" as myModule;
println(myModule.abc());
println(myModule.def);
```