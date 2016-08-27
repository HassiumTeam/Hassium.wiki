Hassium supports builtin threading. This means that two tasks or functions can be executing side-by-side on different OS threads. Threads created also have access to their creator's stack frame, much like closures/lambdas. This page shall describe the nuances of threading in Hassium.

## 1. Declaring a Thread

Threads are declared as expressions in Hassium using the ```thread``` keyword. The resulting thread is then pushed to the stack so that it can be assigned to a variable, returned, etc. Here is an example of a new thread declaration:
```go
func main () {
    t = thread {
        println ("Hello from another thread!");
    }
}
```

When ran, this code should do nothing, since the new thread object has just been assigned to the variable ```t```. We can start the thread using the ```start``` attribute of the thread object:
```go
func main () {
    t = thread {
         println ("Hello from another thread!");
    }
    t.start ();
}
```

This code should print out the message ```Hello from another thread!```.

## 2. Two Threads One Program

In order to see the true power of threading, let's create a program that will start two threads at once. We'll declare a function that will return a thread to the caller, so that it can be started:
```go
func getThread (name : string) : thread {
    return thread {
        while (true) {
            print (name);
        }
    }
}
```

We can pass in a string parameter to the thread, which will be saved in the stack frame that the returned thread holds. Now from the main method we can call two of these threads and see the output:
```go
func main () {
    getThread ("one").start ();
    getThread ("two").start ();
}
```

This should infinitely produce the output of ```onetwoonetwoonetwoonetwoonetwo``` as both threads are trying to write their variables to the console at the same time.

## 3. Returning From a Thread

If a thread body contains a ```return``` statement, you can access the value returned from the thread's body using the ```returnValue``` property. Here is an example of a function that returns a thread thread that returns a random integer:
```go
use Math;
func getThread () : thread {
    return thread {
        return new Random ().nextInt ();
    }
}
```

From the ```main``` method we can call this thread and get the random value returned:
```go
func main () {
    th = getThread ();
    th.start ();
    while (th.isAlive) ; # Hang until the thread is done.
    println (th.returnValue);
}
```