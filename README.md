*This project has been created as part of the 42 curriculum by llugez*

# pipex

A C program that reproduces shell pipelines using `pipe`, `fork`, `dup2` and `execve`.

## Build

The Makefile is in `utils`.

```bash
cd utils && make
```

## Usage

```bash
./pipex infile cmd1 cmd2 [cmd3 ...] outfile
```

For example, `./pipex infile "grep a" "wc -l" outfile` behaves like:

```bash
< infile grep a | wc -l > outfile
```

### Here document

```bash
./pipex here_doc LIMITER cmd1 cmd2 outfile
```

Input is read from the terminal until a line containing only `LIMITER`, then passed to the first command.

## How it works

1. One pipe is created between each pair of commands.
2. Each command runs in its own child process, with its input and output redirected using `dup2`.
3. Commands are looked up in the directories listed in `PATH`.
4. The parent waits for every child and exits with the status of the last command.
