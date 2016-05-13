# Static (builtin functions)

#### ```null beep (number frequency [default: 800], number duration [default: 200])```
Makes a generic beep (with no arguments) or produces a beep at
the specified frequency and duration.
```go
beep ();
pause ();
beep (4, 500);
```

#### ```null exit (number statusCode)```
Exits with the specified exit code.
```go
if (File.exists (args[0])) {
	exit (0); # all good
} else {
	exit (1); # file doesn't exist, error
}
```
#### ```list fillList (list list, int amount, [object filler = 0])```
Adds the filler to the list for amount times. Then returns the list provided.
```go
list = [];
fillList (list, 200, "hai");
println (list);
```

#### ```string format (string formatString, obj1, obj2, obj3, ...)```
Formats a string filling in the objects.
```go
println (format ("First object: {0}, Second object: {1}", 4, "test"));
```

#### ```object getAttribute (object base, string attribName)```
Returns the attribute of the base object by the attribName.
```go
attrib = getAttribute ("45", "toInt");
println (attrib ());
```

#### ```bool hasAttribute (object base, string attribName)```
Returns true or false depending on if the base object contains an attribute by attribName.
```go
println (hasAttribute ("45", "toInty"));
```

#### ```string input ()```
Returns a line of input from stdin.
```go
println ("You entered " + input ());
```

#### ```char inputChar ()```
Returns a char from the stdin.
```go
while (true)
    println ("Stdin: " + inputChar ());
```

#### ```null pause ()```
Pauses the program execution until a key is pressed.
```go
println ("Press any key to continue");
pause ();
println ("Proceeding");
```

#### ```null print (string text)```
Prints the specified text to the screen.
```go
print ("Hello, World!");
```

#### ```null println (string text)```
Prints the specified text followed by a newline
to the screen.
```go
println ("Hello, World!");
```

#### ```list range (int lower, int upper)```
Returns a list with integers ranging from lower bound to upper.
```go
foreach (x in range (2, 10))
    println (x);
```

#### ```null setAttribute (object base, string attribName, object value)```
Adds an attribute by attribName with the value to the base object.
```go
c = new MyClass ();
setAttribute (c, "increment", lambda (x) { println (x + 1); });
c.increment (3);
```

#### ```null sleep (int milliseconds)```
Sleeps on the current thread for milliseconds length.
```
println ("You can't see me");
sleep (1000);
println ("My time is now");
```

#### ```string type (variable var)```
Returns the type of variable as string.
```go
println (type (5));
println (type ("5"));
println (args);
```