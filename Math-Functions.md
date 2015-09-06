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

The Math class also contains functions:
```
acos
asin
atan
atan2
ceil
cos
cosh
exp
floor
ln
log
log10
max
min
round
sin
sinh
tan
tanh
```