/home/fparol4/x42/tools/gccx/README.md
# gccx - C Compilation and Execution Helper

`gccx` is a shell script to simplify compiling and running C programs with `gcc`. It handles source file discovery, common compilation flags, and execution with or without `valgrind`.

## Usage

```bash
gccx [OPTIONS] [SOURCE_FILES_OR_DIRS] [-- [PROGRAM_ARGS]]
gccx [OPTIONS] [SOURCE_FILES_OR_DIRS] [--v [PROGRAM_ARGS]]
```

If no source files are provided, `gccx` looks for `main.c` in the current directory or `.c` files in a `src/` subdirectory. If a `lib/` directory exists, it will automatically include headers and sources from there.

### Options

*   `-v`: **Verbose output** during compilation and execution.
*   `-w`: **Enable strict warnings** (`-Wall -Wextra -Werror`).
*   `-p`: **Persist executable**. The compiled `exec` file will not be removed after execution.
*   `-fsan`: **Enable AddressSanitizer** (`-fsanitize=address -g3`).
*   `--`: **Execute program**. Arguments following `--` are passed to the compiled program.
*   `--v`: **Execute with Valgrind**. Runs the program using `valgrind` (with `leak-check=full`). Arguments following `--v` are passed to the program.

### Examples

1.  **Compile and run default source(s)**:
    ```bash
    gccx
    ```
2.  **Compile `my_program.c` with warnings**:
    ```bash
    gccx -w my_program.c
    ```
3.  **Run with arguments**:
    ```bash
    gccx my_program.c -- arg1 123
    ```
4.  **Detect memory errors with Valgrind**:
    ```bash
    gccx -fsan my_program.c --v
    ```
5.  **Compile all `.c` files in `project/` and keep executable**:
    ```bash
    gccx -p project/
    ```
