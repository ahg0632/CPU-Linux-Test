# CPU Stress Test

Assignment to stress test a CPU and check how long it takes to complete the workload

## Description

The files in here is provided code meant to run on linux systems using the `perf stat` or `time` command to check timings and performance.

## Setup

**Requirements:**

- Linux System
- C++ compiler
- C++ plugins (Optional)

*MinGW Installer: [mingw](https://www.msys2.org/)*

### Run

- Navigate active directory in console to the respective file path from the files in the repo. Ex.`~/myFile`
- Run the following commmand to compile

```bash
//For g++
g++ main.cpp -o main

//For gcc
gcc main.cpp -o main

//To compile multiple cpp files (versions given)
g++ *.cpp -o main
gcc *.cpp -o main
```

- Run the following command to run the file

```bash
./main

//Another option
main.exe

//main is synonymous with what you named the output file to be after the -o flag
```

### Terminate

- Focus on the terminal window in the IDE
- Press the following keystrokes `Ctrl+c` to terminate the program
