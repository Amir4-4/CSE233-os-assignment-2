# CSE233 Assignment 2

## Description

This repository contains the Lab 5 C examples demonstrating process creation using fork(), the role of the linker, and the role of the loader.

## Project Structure

- `process_creation.c` - Fork example.
- `file1.c` / `file2.c` - Linker example.
- `simple_program.c` - Loader example.
- `Makefile` - Builds all programs.
- `answers.txt` - Explanations of the code, linker, and loader.
- `screenshots/` - Screenshots of compiling and running the programs.

## Installation

Requirements: Ubuntu, GCC, and Make.

Install the required tools:

    sudo apt update
    sudo apt install build-essential

## Usage

Build all programs:

    make

Run the programs:

    ./process_creation
    ./output_program
    ./simple_program

Check dynamic libraries:

    ldd simple_program

Remove compiled programs:

    make clean

## Authors

Anir emil

## License

MIT

## Project Status

Completed
