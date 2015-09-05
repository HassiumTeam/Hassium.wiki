## Static Classes

Classes in Hassium that are static can be used with the syntax:
```
class <ClassName> {
    <Funcs>
}
```

Let's make a static class with the function sayHello() which takes
in a message and displays it to the screen using println.
```
class MyClass {
    func sayHello(msg) {
        println("Hello, message is: " + msg);
    }
}

func main() {
    MyClass.sayHello("Greetings");
}
```

## OO Classes

Hassium has full OOP support, you can make a class that can be instantiated by including the func new(), which acts as the constructor for the class. Then all instance methods need to have the argument this.

Syntax:
```
class <MyClass> {
    func new() {
    }

    func <funcName> (this, <args>) {
    }
}
```

Let's look at the same example as earlier, but as with OOP.
```
class MyClass {
    func new(msg) {
        this.Msg := msg;
    }

    func sayHello(this) {
        println("Message is: " + this.Msg);
    }
}

func main() {
    mc := new MyClass("Greetings");
    mc.sayHello();
}

```