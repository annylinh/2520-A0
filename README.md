# CIS*2520 Assignment 0

## Build Instructions 
```bash
make
LD_LIBRARY_PATH=./lib ./bin/a0

## What I Learned 
How to separate code into translation units (.h and .c files).

How to compile object files and link them into a shared library.

How to dynamically link an executable with a .so library.

How to use Makefile with explicit rules.

## Issues / Surprises
Remembering to set LD_LIBRARY_PATH so the program can find the shared library.

The Makefile must not use pattern rules, so each rule was written explicitly.

## Disclosure
To finish this assignment, I got help from tutor, and consulted ChatGPT
