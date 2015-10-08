# Core Features of Hassium

## While Loop

Syntax:
```go
while (<condition>)
	<statements>
```

Can be used to execute code as long as the condition
is met and returns true.

Examples:
```go
x = 0;
while (x < 4) {
	println(x);
	x++;
} # prints 0 1 2 3
```

```go
while (true) {
	println("INFINITE");
} # Infinite loop
```

## Do While Loop

Syntax:
```go
do
    <statements>
while (<condition>);
```

Executes statements, then determines if a condition returns true executes the statements repeatedly until the condition returns false.

Example:
```go
ids = [6, 7, 8, 10];
sum = 0;
i = 0;

do {
    sum += ids[i];
    i++;
} while (i < 4);

println(sum);
```
    
## For loop

Syntax:
```go
for(<statement>; <condition>; <statement>)
	<statements>
```

Runs a statement initially, then runs a statement and a block
of statements as long as the condition returns true.

Examples:
```go
for (x = 0; x < 10; x++) {
	println(x);
}
```

```go
for (inp = input(); inp != "quit"; print(">")) {
	println("Inp is not equal to quit");
}
```

## Functions

Syntax:
```go
func <funcName>(<args>) {
	<statements>
}
```

Contains a code block that can return the result of statements
that can optionally operate on a list of arguuments.

Examples:
```go
func add(num1, num2) {
	return num1 + num2;
}

println(add(4, 5));
```

## Classes

Syntax:
```go
class <ClassName> {
    <Funcs>
}
```

Classes can have methods or attributes and are accessed with class.method

Examples:
```go
class MyClass {
    func MyFunc() {
        println("Hello, World");
    }
}

func main() {
    MyClass.MyFunc();
}
```

## Labels and Gotos

Note: Labels and gotos are always highly discouraged as they lead to spaghetti code.

Syntax:
```go
<labelName>:
<code>
goto <labelName;
```

A label defines a place in the program similar to a breakpoint. By itself it doesn't do anything. A goto goes to the label, moving execution to that point.

Example:
```go
func main () {
    x = 0;
    a:
    x++;
    println(x);
    if (x < 10)
        goto a;
    println("Done");
}
```

## Tuples

You can declare a tuple in Hassium with either:
```go
tuple <TupleName> (<values>);
```
OR
```go
tuple <TupleName> <values>;
```

Here is an example tuple:
```go
tuple myTuple = ("this", 4, 5);
```

To access values from this we can do:
```go
println(myTuple.Item0);
println(myTuple.Item1);
println(myTuple.Item2);
```

In addition you can also use the ```go Tuple.add()``` and ```go Tuple.remove()``` methods on the tuple object.