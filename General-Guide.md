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