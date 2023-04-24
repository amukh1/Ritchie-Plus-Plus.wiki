# Getting started

## Installation

If on Windows:
```sh
$ git clone https://github.com/amukh1/Ritchie-Plus-Plus
$ cd Ritchie-Plus-Plus
$ g++ *.cpp -o rpp
$ move ./rpp ../
```

On Linux:
```
$ git clone https://github.com/amukh1/Ritchie-Plus-Plus
$ cd Ritchie-Plus-Plus
$ g++ *.cpp -o rpp
$ sudo cp ./rpp /usr/bin
```

## Basic Usage

Basic Example Program:
```
import "stdio"; /* For println, print functions */
import "stdlib"; /* For exit function */

func main(argc, argv) {
   println("Hello World!", 12);
   return 0;
};
```