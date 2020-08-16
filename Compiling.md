In this course, we use C++ as the language to explore, develop and understand fundamental data structure such as collections (i.e., `Bags`), lists, stacks, queues, trees, etc. There are myriad IDE's that can facilitate the development of software. For example, some of the more popular ones to date include:

* CLion
* Eclipse
* Visual Studio Code
* Visual Studio
* Xcode

While you are encouraged to explore the use of these IDE's, "product support" will not be given for any of these products. Fundamentally, underneath the hood, each of these uses a compiler such as `g++` or `clang`. As such, we shall provide instruction on how to compile files from the command line using these compilers. Your instructor will merely utilize a text editor to code the source files and the command line to compile these files. All your assignments shall include basic compiling instructions, but again, you are free to utilize any products you feel will facilitate your efforts.

Below we present how to compile some simple C++ programs using the `g++` compiler.

**Compiling files**

To simply compile a file and create an executable, we use `g++` as follows:

```bash
g++ somefile.cpp
```

Assuming there are no syntax errors with `somefile.cpp`, the above command will compile, link and create an executable named `a.out` (or `a.exe on a Windows machine). Thus, to execute the executable, one would merely type:

```bash
./a.out
... program specific input/output ...
```

The executable `a.out` (or `a.exe`) is not a semantically rich name. If one desires to name their executable, command line "switches" allow the developer to dictate the name of the executable. Suppose we wish to name our executable `foo` (or `foo.exe` on a Windows machine). This would be accomplished as follows:

```bash
g++ -o foo somefile.cpp
```

Here, the extra `-o` is known as a command line "switch". The string following the `-o` (`foo` in this case) is what the developer would like to name the executable. Assuming the above command succeeded, one would execute the program as such:

```bash
./foo
... program specific input/output ...
```

Notice we've always used `./` as a prefix to the executable. This is done simply because most operating systems don't have the current directory in the "path" of where to look for executable commands as a safety precaution. In most operating systems, `.` is an alias for the current directory. Thus, `./foo` means execute a program named `foo` that exists in the current directory.

While the above commands are sufficient for compiling source code, often we would like the compiler to do more for us, or take into account certain features of a specific version of C++. This is accomplished using additional command line switches. For example, it would be nice if the compiler could _warn_ us of issues. The `-W` switch is used to generate warnings for us. Following that switch is a level indicator that's used to dictate how many or what type of warnings to consider. As we are learning to develop software, it would be nice to have the compiler give us any and all warnings about our source code. As you might imagine, `all` is the level we desire here, so the additional switch would make compiling look like:

```bash
g++ -o foo -Wall somefile.cpp
```

Now, the output of running `g++` will contain any warnings about our source code that we should consider fixing.

Finally (for now), our source code may utilize features from a specific version of C++. To tell `g++` what version to compile against, we use the `-std=...` switch. For example, we may use features that are available only in C++14 and beyond. To tell `g++` this, we would compile our source file as:

```bash
g++ -o foo -Wall -std=c++14 somefile.cpp
```
