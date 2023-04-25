# Getting started

## Installation

On Windows (Powershell):
```sh
$ git clone https://github.com/amukh1/Ritchie-Plus-Plus
$ cd Ritchie-Plus-Plus
$ g++ *.cpp -o rpp
$ move ./rpp ../
```

On Linux:
```sh
$ git clone https://github.com/amukh1/Ritchie-Plus-Plus
$ cd Ritchie-Plus-Plus
$ g++ *.cpp -o rpp
$ sudo cp ./rpp /usr/bin
```

## Basic Usage

Basic Example Program:
[index.rpp]
```c
import "stdio"; /* For println, print functions */
import "stdlib"; /* For exit function */

func main(argc, argv) {
   println("Hello World!", 12);
   return 0;
};
```

## Compilation

On Windows (Powershell):
```sh
$ ./rpp ./index.rpp -o index
$ cat index.asm
```
Use an [online assembler](https://www.jdoodle.com/compile-assembler-nasm-online/)
```
Hello World!
```

On Intel Linux (x86_32-64):
```
$ rpp ./index.rpp -o index
$ nasm -f elf ./index.asm
$ ld -m elf_i386 -o -s ./index.o -o index
$ ./index
```
```
Hello World!
```

On Linux:
(Install QEMU first, check README)
```
$ rpp ./index.rpp -o index
$ nasm -f elf ./index.asm
$ ld -m elf_i386 -o -s ./index.o -o index
$ qemu-i386 ./index
```
```
Hello World!
```

