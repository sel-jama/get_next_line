# `char *get_next_line(int fd)`

[Buffer lifecycle](#buffer-lifecycle) · [Interface and source files](#interface-and-source-files)

Read one allocated line from an open file descriptor. A returned line retains its newline when present. The caller frees each successful result and stops on `NULL`.

| Input bytes | First call | Second call | Third call |
| --- | --- | --- | --- |
| `red\nblue` | `"red\n"` | `"blue"` | `NULL` |

A read can fetch bytes on both sides of a newline. The function keeps the suffix for the next call in one saved buffer. Read one descriptor through to EOF before switching to another.

### Read standard input

Save this as `main.c` alongside the sources.

~~~c
#include "get_next_line.h"

int main(void)
{
    char *line;
    while ((line = get_next_line(0)) != NULL) {
        fputs(line, stdout);
        free(line);
    }
    return 0;
}
~~~

~~~sh
cc -include stdint.h -D BUFFER_SIZE=8 main.c get_next_line.c get_next_line_utils.c -o read_lines
printf 'red\nblue' | ./read_lines
~~~

The build command includes `stdint.h` so the utility source can use `SIZE_MAX` on Linux.

[Implementation](get_next_line.c) · [Header](get_next_line.h)

## Buffer lifecycle

~~~mermaid
flowchart TD
    S["Saved suffix"] --> R["Read until newline or EOF"]
    R --> L["Allocate returned line"]
    L --> T["Copy suffix after newline"]
    T --> S
    L --> C["Caller frees returned line"]
~~~

[ft_read_save](get_next_line.c) allocates a `BUFFER_SIZE + 1` buffer, calls `read`, and joins the new bytes to saved state. `get_myline` copies through the first newline into a separate allocation. `ft_rest` allocates the remaining suffix and releases the previous saved string.

This separates the lifetime of the caller-owned line from internal state. A line longer than `BUFFER_SIZE` spans multiple reads, while a short line can leave several bytes cached for the next call. Repeated string joins and suffix copies add allocation and copying overhead for long lines.

## Interface and source files

| File | Role |
| --- | --- |
| [get_next_line.h](get_next_line.h) | Declaration, includes, default buffer size |
| [get_next_line.c](get_next_line.c) | Read loop, line extraction, saved suffix |
| [get_next_line_utils.c](get_next_line_utils.c) | String, memory, and allocation helpers |

The default `BUFFER_SIZE` is `8` and can be overridden at compile time. This checkout contains a function library with no enabled application entry point. The driver above is a complete example.

### Scope and error handling

The implementation maintains one static saved pointer, so interleaved reads from different descriptors share that state. `NULL` covers both EOF and failure. Callers stop on `NULL` and own only successfully returned lines. Error paths free saved storage without consistently resetting the static pointer, so reusing the function after a read failure requires additional care. The sample demonstrates a single descriptor read through completion.
