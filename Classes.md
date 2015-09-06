## Static Classes

Classes in Hassium that are static can be used with the syntax:
```go
class <ClassName> {
    <Funcs>
}
```

Let's make a static class with the function sayHello() which takes
in a message and displays it to the screen using println.
```go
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
```go
class <MyClass> {
    func new() {
    }

    func <funcName> (this, <args>) {
    }
}
```

Let's look at the same example as earlier, but as with OOP.
```go
class MyClass {
    func new(msg) {
        this.Msg = msg;
    }

    func sayHello(this) {
        println("Message is: " + this.Msg);
    }
}

func main() {
    mc = new MyClass("Greetings");
    mc.sayHello();
}

```

## Extending Classes

When you extend a class it means that the new class inherits
all the members from the class it is extending. The syntax for this is:
```go
class <FirstClass> {
    <FirstFuncs>
}

class <SecondClass> : <FirstClass> {
    <SecondFuncs>
}

func main() {
    <FirstClass>.<FirstFuncs>();
    <SecondClass>.<SecondFuncs>();
    <SecondClass>.<SecondFuncs>();
}
```

In this case SecondClass inherits all the funcs from the first class.
SecondClass now has all of the new functions it declares plus everything
from the first class. Here's an example of extending in action:
```go
class Dog {
        func new(name) {
                this.Name = name;
        }

        func showName(this) {
                println(this.Name);
        }

        func bark(this) {
                println("Woof!");
        }
}

class BigDog : Dog {
        func new() {
        }

        func growl(this) {
                println("GRRRR");
        }
}

func main() {
        fiddo = new Dog("Fiddo");
        fiddo.showName();
        fiddo.bark();
        bigDog = new BigDog();
        bigDog.bark();
        bigDog.growl();
}
```