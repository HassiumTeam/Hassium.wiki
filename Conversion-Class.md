# Convert class (static)

## double Convert.toDouble(string | int | byte | double)
Takes in a value of any of the listed data types, converts it to a double, and returns it.

```
println(Convert.toDouble(3));
println(Convert.toDouble("4.5"));
println(Convert.toDouble(File.readBytes("test.bin")[0]));
println(Convert.toDouble(4.5));
```

## int Convert.toInt(string | int | byte | double)
Takes in a value of any of the listed data types, converts it to an int, and returns it.

```
println(Convert.toInt(3));
println(Convert.toInt("4.5"));
println(Convert.toInt(File.readBytes("test.bin")[0]));
println(Convert.toInt(4.5));
```

## string Convert.toString(string | int | byte | double)
Takes in a value of the listed data types, converts it to a string, and returns it.

```
println(Convert.toString(3));
println(Convert.toString("4.5"));
println(Convert.toString(File.readBytes("test.bin")[0]));
println(Convert.toString(4.5));
```