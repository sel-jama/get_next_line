# Get Next Line

> C · Buffered I/O · File descriptors

A 42 C exercise that reads one line at a time from a file descriptor, buffering bytes that belong to the next line.

![Reading past a line. One read can span a newline. Keep the suffix for the next call.](docs/project-diagram.svg)

## Interface

~~~c
char *get_next_line(int fd);
~~~

Pass an open file descriptor. Each successful call returns a heap-allocated line, including the newline when present. Free it after use. A `NULL` result ends the read loop.

## Use it in a C program

Include [`get_next_line.h`](get_next_line.h) and compile both source files alongside your own program. This checkout has no standalone entry point.

~~~bash
cc -D BUFFER_SIZE=32 main.c get_next_line.c get_next_line_utils.c -o read_lines
~~~

[`get_next_line.c`](get_next_line.c) contains the read and buffering logic. The implementation uses one saved buffer, so read a single descriptor through to EOF before switching streams.
