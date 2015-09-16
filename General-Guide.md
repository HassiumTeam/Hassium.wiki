# Programming In Hassium from the Bottom Up

## Part 1: Setting up Hassium
Hassium is distributed in two ways, through source and binary form. It is recommended that you download the latest binary from the "Releases" section of the Hassium GitHub, as this almost guarantees that the version you are getting is stable and recommended for use. If you choose to download from source you will need to compile it either with ```xbuild Hassium/src/Hassium.sln``` in *nix or by building in Visual Studio on Windows.

Once you have the binary it is also recommended that you add it to your PATH. On Windows move the Hassium.exe to ```C:\Windows\Hassium.exe```. For *nix users you should create a file called /usr/bin/hassium with the following contents:
```
#!/bin/bash
mono ~/Downloads/Hassium/src/Hassium/bin/Debug/Hassium.exe $1 $2 $3 $4 $5 $6 $7 $8 $9
```

Check you have everything set up correctly by making a file called test.has with your favorite editor with the following contents:
```
func main() {
    println("Hello, World!");
}
```

Now run ```hassium test.has```. The output on the console should be: ```Hello, World!```

Congratulations! You have just run your first Hassium program. Give yourself a pat on the back.

## Part 2: The Basics of a Hassium Program
Now let's take a look at the hello world program we wrote in Part 1. In Hassium, every program has a ```func main()```. Func is short for function, which if you've ever programmed before or know basic math, should be familiar. A function is a block of code that is executed by the Hassium interpreter. Just like in most programming languages, main() is the first function to get called, executing the code inside.

In our example, the code inside main() is ```println("Hello, World!");```. println is a function call that is builtin to Hassium, short for print line. It takes in what is called an argument, which here is the string ```"Hello, World"``` and writes it on the screen, then a newline or ```\n``` character following it.

The code that is part of main() or any other function for that matter has an opening and closing bracket ```{  }```. Inside these brackets are where the code will go.

## Part 3: Simple Hassium Functions
Hassium has a few functions that are in the global namespace. You have already met one called ```println()```. Other functions in the global namespace include ```input()``` ```print()``` ```cls()``` ```pause()```. You can call these functions simply by calling their names, such as ```input()```. Functions can take in arguments and can have what are called return values. Return values are what the function is sending back to whatever is calling it.

Say you had a program that wanted to get user input and echo it back the the user (very useful, right?). You'd start with a println telling the user to input some text, then you'd store the text they enter in a variable. Finally you'd println to the screen the variable containing the text and a little message to the user. Let's look at this in action:
```
func main() {
    println("Enter some text: ");
    text = input();
    println("You entered: " + text);
}
```

The function ```input()``` takes input from the keyboard and returns it back, in this case, to the variable text. Text is then displayed to the screen alongside a message. Notice the ```+``` between the string ```"You entered: "``` and the variable ```text```. This concatenates the two strings together into one argument to send to the println function.

## Part 4: Builtin Classes
Hassium comes with some builtin classes that you can call static functions from. The most common example of this is the Console class. In Hassium, the Console class contains functions for manipulating the console, including beeping, title management, colors, and more. Let's take a look at the beep() function of the Console class in a program that uses ```pause()``` to trigger sounds form the console.
```
func main() {
    println("Press any key to hear a generic beep");
    pause();
    Console.beep();
    println("Press any key to hear a beep at 30,000 hertz for 4 seconds");
    pause();
    Console.beep(30000, 4000);
}
```

The program starts with prompting the user to hit a key to continue. This is then done with the ```pause()``` function, which halts execution until a key has been pressed. After the pause there is the line ```Console.beep();```. This makes a generic beeping sound from your speakers. Following this there is another message and a ```pause()```, then beep() is called again, this time with two arguments ```Console.beep(30000, 4000);```. The two arguments are the pitch in hertz (30,000 might hertz your ear a bit. No? Okay, I'm done) and the second is the duration of the beep in milliseconds. These two arguments effect how the beep is being produced and heard.

What's most important to note here is that in order to call the function ```beep()``` you must reference it with ```Console.beep()```. That is because Console is the class that contains the function itself.

## Part 5: Builtin Modules
Hassium comes with a few builtin modules that you can use in your project. These modules contain classes with methods that aren't necessarily used all the time, so they don't clog up RAM. The syntax for using a module in your project is:
```
use <ModName>;
```

Generally this should go at the top of the file although it can go almost anywhere in the program.

Let's take a look at the IO module, which contains the classes File, Dictionary, and Path. This module is imported with ```use IO;```. Now in our ```func main()``` we can call these classes and their methods. Let's take a look at an example of a program that reads the text from a file path and displays it.

```
use IO;

func main() {
    print("Enter the path to a file: ");
    path = input();
    if (File.exists(path)) {
        contents = File.readText(path);
        println(contents);
    }
    else {
        println("File does not exist!");
    }
}
```

We start with prompting the user for a path, the user enters one into the variable ```path```. The program then uses an if statement to check if the file exists, and if so reads the text from the file path and displays it. If the file does not exist it will display an error message.