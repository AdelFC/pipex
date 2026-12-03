# pipex

School 42 project · C · 2025

A C program that reproduces the shell pipeline `< infile cmd1 | cmd2 > outfile`, using `pipe`, `fork`, `dup2` and `execve`.

![pipex demo](docs/demo.gif)

## What it does

- Reads the input file, runs the first command on it, pipes the result into the second command and writes the output file.
- Runs each command in its own child process and finds it through `PATH`, or directly when given an absolute path.
- Reports a missing input file or an unknown command without crashing.

## Run it

Requires `cc` and `make`.

    make
    ./pipex infile "grep a" "wc -l" outfile

This produces the same output file as `< infile grep a | wc -l > outfile`.
