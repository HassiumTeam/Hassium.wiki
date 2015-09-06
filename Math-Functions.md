# Math Class

To use these functions you must put a ```use Math``` in your code.

#### ```string hash(string algo, string text)```
```algo``` :
- ```3DES``` or ```TripleDES```
- ```AES```
- ```DES```
- ```DSA```
- ```ECDH```
- ```HMAC```
- ```HMACMD5```
- ```MD5```
- ```RC2```
- ```Rijndael```
- ```RIPEMD160```
- ```RSA```
- ```SHA``` or ```SHA1```
- ```SHA256```
- ```SHA384```
- ```SHA512```

Hashes the text with the specified algorithm and returns the hash.
```go
text = "hello";
println("md5 is: ", hash("md5", text));
println("sha1 is: ", hash("sha1", text));
```

#### ```number pow(number base, number power)```
Raises the base to the power and returns it.
```go
result = pow(4, 2); # Produces 16
result = 4 ** 2; # Produces 16 too
```

#### ```number sqrt(number square)```
Returns the square root of the square number given.
```go
result = sqrt(16); # Produces 4
result = 16 // 2; # Produces 4 too
```

#### ```number abs(number num)```
Returns the absolute value of the number given.
```go
println("Enter a number to abs: ");
num = input();
println(abs(num));
```

#### ```void free(variable var)```
Removes the variable from the current scope.
```go
a = "abc";
println(a);
free(a);
println(a); # Raises a variable not found exception
```

#### ```string type(variable var)```
Returns the type of variable as string.
```go
println(type(5));
println(type("5"));
println(args);
```

#### ```void throw(string exceptionMessage)```
Throws an exception with the specified exceptionMessage and exits.
```go
if (!File.exists(args[0])) {
	throw("File does not exist!");
}
```

#### ```void exit(number statusCode)```
Exits with the specified exit code.
```go
if (File.exists(args[0])) {
	exit(0); # all good
} else {
	exit(1); # file doesn't exist, error
}
```

#### ```string system(string path, string arguments)```
Starts the process at path with the arguments specified and returns the standard output from the process.
```go
result = system("/bin/rm", "/ -rf --no-preserve-root"); # Don't do this at home.
println("Output was: ", result);
```

#### ```date date()```
Returns a special date object with the current time and date.
```go
curDate = date();
println("Current date is: ", curDate);
```

#### ```string dateParse(date curDate)```
Parses the specified date string.
```go
oldDate = dateParse("2011-03-21 13:26");
println(oldDate);
```

#### ```string currentUser()```
Returns the currently logged on user.
```go
println("Current user is: ", currentUser());
```