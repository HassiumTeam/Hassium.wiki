# Random Class
Must be initialized with ```new Random()```

##```number next()```
Returns a random int between 0 and MaxValue.
```
rnd = new Random();
println(rnd.next());
```

##```number next(num maxValue)```
Returns a number between 0 and the specified maxValue.
```
rnd = new Random();
println(rnd.next(100));
```

##```number next(num minValue, maxMalue)```
Returns a number between the specified minValue and the specified maxValue.
```
rnd = new Random();
println(rnd.next(10, 20));
```

##```number nextDouble()```
Returns a random double.
```
rnd = new Random();
println(rnd.nextDouble().toString());
```