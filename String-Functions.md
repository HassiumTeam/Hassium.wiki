# String functions

## Base functions

#### ```string String.toLower()```
Returns a lowercase version of the string.
```go
myStr = "HELLO";
println(myStr.toLower());
```

#### ```string String.toUpper()```
Returns an uppercase version of the string.
```go
myStr = "hello";
println(myStr.toUpper());
```

#### ```bool String.startsWith(string prefix)```
Returns true if the string starts with the speicified prefix, otherwise returns false.
```go
if (args[0].startsWith("abc"))
	println("args[0] starts with abc");
else
	println("args[0] doesn't start with abc");
```

#### ```bool String.endsWith(string suffix)```
Returns true if the string ends with the speicified sufix, otherwise returns false.
```go
if (args[0].endsWith("xyz"))
	println("args[0] ends with xyz");
else
	println("args[0] doesn't start with xyz");
```

#### ```string String.getAt(number index)```
Get's the character at the specified index and returns it.
```go
myStr = "Hello, World!";
println(myStr.getAt(2));
```

#### ```string String.substring(number startIndex, number length)```
Returns a substring starting at the startIndex for the specified length.
```go
myStr = "Hello, world!";
println(myStr.substring(2, 3));
```

#### ```string String.concat(string newString)```
Returns a new string that has been concatanated with the specified new string.
```go
myStr = "Hello, ";
myStr = myStr.concat("World!");
println(myStr);
```

#### ```bool String.contains(string characters)```
Returns true if the string contains the specified characters, otherwise returns false.
```go
if (args[0].contains("a"))
	println("The string has a");
else
	println("The string does not contain a");
```

#### ```array String.split(string character)```
Returns a new array splitting the string on the specified character.
```go
myStr = "The quick brown fox jumps over the lazy dog";
words = myStr.split(" ");
foreach (word in words)
	println(word);
```

#### ```string String.replace(string oldPart, string newPart)```
Returns a new string with the old part replaced with the new part.
```go
myStr = "ello world!";
myStr = myStr.replace("ello", "hello");
```

#### ```number String.index(string character)```
Returns the index number of the string at the character.
```go
myStr = "Hello World";
println(myStr.index("e"));
```

#### ```number String.lastIndex(string character)```
Returns the last index number of the string at the character.
```go
myStr = "Hello World";
println(myStr.lastIndex("l"));
```

#### ```string String.padLeft(number length)```
Returns a new string left-padded to the length specified.
```go
myStr = "Hello World";
myStr = myStr.padLeft(20);
println(myStr.length);
```

#### ```string String.padRight(number length)```
Returns a new string right-padded to the length specified.
```go
myStr = "Hello World";
myStr = myStr.padRight(20);
println(myStr.length);
```

#### ```string String.trim()```
Returns a new string with all of the whitespace characters removed.
```go
myStr = "  \n \n h   \nello  world!";
myStr = myStr.trim();
```

#### ```string String.trimLeft()```
Returns a new string with all of the left-hand whitespace characters removed.
```go
myStr = "\n\n\nHello World";
myStr = myStr.trimLeft();
```

#### ```string String.trimRight()```
Returns a new string with all of the right-hand whitespace characters removed.
```go
myStr = "Hello World\n\n\n";
myStr = myStr.trimRight();
```

#### ```number String.length```
Property that represents how long the string is.
```go
println(args[0].length);
```