# Libft

A custom C static library developed as part of the **42 School Libft project**. It reimplements a collection of standard C library functions and adds utility functions for string manipulation, memory management, file-descriptor output, and linked-list operations.

The project is built as a static archive named `libft.a`, which can be linked into other C programs.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Build](#build)
- [Usage](#usage)
- [Available Functions](#available-functions)
- [Makefile Rules](#makefile-rules)
- [Project Structure](#project-structure)

## Features

- Reimplementations of common character, string, and memory functions.
- Additional string utilities such as `ft_split`, `ft_strtrim`, and `ft_itoa`.
- Output functions that write to a specified file descriptor.
- Bonus singly linked-list utilities using the `t_list` structure.
- A single public header: `libft.h`.

## Requirements

- A C compiler (`cc` or `gcc`).
- `make`.
- The standard C development tools, including `ar` for creating static archives.

## Build

Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd <repository-directory>
```

Build the mandatory part:

```bash
make
```

This creates the static library:

```text
libft.a
```

Build the bonus linked-list functions:

```bash
make bonus
```

To rebuild the project from scratch:

```bash
make re
```

## Usage

Include the library header in your C source file:

```c
#include "libft.h"
```

Compile your program and link it against `libft.a`:

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o program
```

For example:

```c
#include "libft.h"
#include <stdio.h>

int main(void)
{
    char *text;

    text = ft_strdup("Hello from Libft!");
    if (!text)
        return (1);

    printf("%s\n", text);
    free(text);
    return (0);
}
```

Compile and run:

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o program
./program
```

If your program uses the linked-list functions, build the bonus part with `make bonus` before linking.

## Available Functions

### Character checks and conversion

| Function | Description |
|---|---|
| `ft_isalpha` | Checks whether a character is alphabetic. |
| `ft_isdigit` | Checks whether a character is a decimal digit. |
| `ft_isalnum` | Checks whether a character is alphanumeric. |
| `ft_isascii` | Checks whether a value belongs to the ASCII range. |
| `ft_isprint` | Checks whether a character is printable. |
| `ft_toupper` | Converts a lowercase letter to uppercase. |
| `ft_tolower` | Converts an uppercase letter to lowercase. |

### String functions

| Function | Description |
|---|---|
| `ft_strlen` | Calculates the length of a string. |
| `ft_strlcpy` | Copies a string into a size-limited destination. |
| `ft_strlcat` | Appends a string to a size-limited destination. |
| `ft_strncmp` | Compares up to a specified number of characters. |
| `ft_strchr` | Finds the first occurrence of a character. |
| `ft_strrchr` | Finds the last occurrence of a character. |
| `ft_strnstr` | Locates a substring within a limited length. |
| `ft_strdup` | Allocates and returns a duplicate of a string. |
| `ft_substr` | Creates a substring. |
| `ft_strjoin` | Concatenates two strings into a new allocation. |
| `ft_strtrim` | Trims specified characters from the beginning and end of a string. |
| `ft_split` | Splits a string using a delimiter character. |
| `ft_strmapi` | Applies a function to each character and returns a new string. |
| `ft_striteri` | Applies a function to each character in place. |
| `ft_atoi` | Converts a string to an integer. |
| `ft_itoa` | Converts an integer to a string. |

### Memory functions

| Function | Description |
|---|---|
| `ft_memset` | Fills a memory area with a byte value. |
| `ft_bzero` | Sets a memory area to zero. |
| `ft_memcpy` | Copies a memory area. |
| `ft_memmove` | Copies a memory area while handling overlapping regions. |
| `ft_memchr` | Searches a memory area for a byte value. |
| `ft_memcmp` | Compares two memory areas. |
| `ft_calloc` | Allocates memory and initializes it to zero. |

### File-descriptor output

| Function | Description |
|---|---|
| `ft_putchar_fd` | Writes a character to a file descriptor. |
| `ft_putstr_fd` | Writes a string to a file descriptor. |
| `ft_putendl_fd` | Writes a string followed by a newline. |
| `ft_putnbr_fd` | Writes an integer to a file descriptor. |

### Bonus: linked-list functions

The bonus part provides operations for a singly linked list. Its node structure is declared in `libft.h`:

```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}   t_list;
```

| Function | Description |
|---|---|
| `ft_lstnew` | Creates a new list node. |
| `ft_lstadd_front` | Adds a node to the beginning of a list. |
| `ft_lstsize` | Counts the nodes in a list. |
| `ft_lstlast` | Returns the last node of a list. |
| `ft_lstadd_back` | Adds a node to the end of a list. |
| `ft_lstdelone` | Deletes one node using a supplied delete function. |
| `ft_lstclear` | Deletes and frees an entire list. |
| `ft_lstiter` | Applies a function to every node's content. |
| `ft_lstmap` | Creates a new list by applying a function to each node's content. |

## Makefile Rules

| Rule | Description |
|---|---|
| `make` / `make all` | Compiles the mandatory functions and creates `libft.a`. |
| `make bonus` | Compiles and adds the bonus linked-list functions to `libft.a`. |
| `make clean` | Removes object files. |
| `make fclean` | Removes object files and `libft.a`. |
| `make re` | Performs a full rebuild. |

The project is compiled with:

```text
-Wall -Wextra -Werror
```

## Project Structure

```text
.
├── Makefile
├── libft.h
├── ft_*.c
└── ft_lst*_bonus.c
```

- `libft.h` contains the function prototypes and linked-list structure.
- `ft_*.c` contains the mandatory function implementations.
- `ft_lst*_bonus.c` contains the bonus linked-list implementations.
- `Makefile` builds the static library.

## Notes

- Functions that allocate memory return pointers that the caller is responsible for freeing, unless their behavior indicates otherwise.
- The bonus functions are added to the archive by running `make bonus`.
- This library is intended for use in C projects and as a reusable foundation for later 42 School projects.
