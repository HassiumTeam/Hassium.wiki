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