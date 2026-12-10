# `char *get_next_line(int fd)`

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
