# GDB: GNU Debugger

## Run
A pre-requisite is to compile and link our program using the `-g` option.
> It produce debugging information in the operating system’s native format
> (stabs, COFF, XCOFF, or DWARF). GDB can work with this debugging information.

Then start GDB by running the command:
```shell
$ gdb executable_name
```

## Set breakpoints and run into the program
The `break` command insert breakpoints into the program, to which the debugger
will stop to.

```shell
(gdb) break function_name
(gdb) break 31  // breaks at a specific line
(gdb) break file_name:31 // breaks at a specific line of a specific src file
(gdb) break info // print all breakpoints recorded
```

Start the execution with the `run` command.
`continue` causes the debugger to move to the next breakpoint.
`next` causes the debugger to execute the current command, and stop again,
showing the next command in the code to be executed.
`step` causes the debugger to execute the current command, and if it is a
function call - break at the beginning of that function.

## Inspect
Print the content of a specific variable using:
```shell
(gdb) print x
```

Print the functions call stack using:
```shell
(gdb) where
(gdb) bt
```

`(gdb) frame 2` command tells the debugger to switch to the given stack frame (here
the third function of the stack.
