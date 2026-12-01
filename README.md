# Libft

Libft is a static C utility library that implements 34 functions for working with bytes, strings, integers, and Unix file descriptors. Include `libft.h` in a C program and link against `libft.a` to reuse the functions.

## Overview

Libft was developed as part of the 42 School Common Core. The default build packages 23 reimplementations of C and Unix library routines and 11 additional utilities in a single archive.

## Features

- Classify ASCII characters and convert letter case.
- Initialize, copy, search, and compare raw byte ranges.
- Search and compare null-terminated strings, copy or append within a destination size, and allocate substrings or tokens.
- Apply indexed callbacks either to a new string or to an existing writable buffer.
- Parse decimal integers, format them as strings, or send them directly to a file descriptor.

## Technical Overview

[libft.h](libft.h) collects the public declarations behind an include guard. Each public function has its own C source file. The digit-counting helper in [ft_itoa.c](ft_itoa.c) and the token-counting helper in [ft_split.c](ft_split.c) use `static` linkage and stay local to their source files.

Byte routines take an explicit length and can process embedded zero bytes. String routines work with null-terminated input. Successful byte and string searches return pointers into the original buffer. Functions that allocate strings or buffers transfer ownership to the caller. Free a successful `ft_split` result by freeing each token and then the pointer array. Allocation failures are handled at individual call sites, with a partial-allocation limitation in `ft_split` described below.

The library uses `malloc` for allocation and `write` for file descriptor output. The public header includes `<stdlib.h>` and `<unistd.h>`.

## Function Reference

The tables describe this checkout's implementation.

### C and Unix library reimplementations

#### Character classification and case conversion

| Function | Description |
| --- | --- |
| [`ft_isalpha`](ft_isalpha.c) | Returns 1 for an ASCII letter and 0 otherwise. |
| [`ft_isdigit`](ft_isdigit.c) | Returns 1 for a decimal digit from `'0'` through `'9'` and 0 otherwise. |
| [`ft_isalnum`](ft_isalnum.c) | Returns 1 for an ASCII letter or decimal digit and 0 otherwise. |
| [`ft_isascii`](ft_isascii.c) | Returns 1 for values from 0 through 127 and 0 otherwise. |
| [`ft_isprint`](ft_isprint.c) | Returns 1 for ASCII values from 32 through 126, including space, and 0 otherwise. |
| [`ft_toupper`](ft_toupper.c) | Converts an ASCII lowercase letter to uppercase and returns other values unchanged. |
| [`ft_tolower`](ft_tolower.c) | Converts an ASCII uppercase letter to lowercase and returns other values unchanged. |

#### Byte operations

| Function | Description |
| --- | --- |
| [`ft_memset`](ft_memset.c) | Fills `n` bytes with the value converted to `unsigned char` and returns the buffer. |
| [`ft_bzero`](ft_bzero.c) | Sets `n` bytes to zero by calling `ft_memset`. |
| [`ft_memcpy`](ft_memcpy.c) | Copies `n` bytes forward and returns the destination. Use with nonoverlapping ranges. |
| [`ft_memmove`](ft_memmove.c) | Copies `n` bytes and returns the destination. Selects a direction that preserves unread bytes in overlapping ranges within the same array. |
| [`ft_memchr`](ft_memchr.c) | Returns a pointer to the first matching byte among the first `n` bytes, or `NULL`. |
| [`ft_memcmp`](ft_memcmp.c) | Returns the difference between the first unequal unsigned bytes within `n` bytes, or zero if all compared bytes match. |

#### String operations

| Function | Description |
| --- | --- |
| [`ft_strlen`](ft_strlen.c) | Counts bytes before the terminating null byte. |
| [`ft_strchr`](ft_strchr.c) | Returns a pointer to the first matching character, including the terminator when searching for `'\0'`, or `NULL`. |
| [`ft_strrchr`](ft_strrchr.c) | Returns a pointer to the last matching character, including the terminator when searching for `'\0'`, or `NULL`. |
| [`ft_strncmp`](ft_strncmp.c) | Compares up to `n` bytes, stopping at a mismatch or terminator. Returns the unsigned-byte difference at the stop position or zero if the compared prefix matches. |
| [`ft_strnstr`](ft_strnstr.c) | Finds the first full match for a substring within the first `len` bytes of the haystack. Returns the haystack for an empty needle or `NULL` when no match is found. |
| [`ft_strlcpy`](ft_strlcpy.c) | Copies up to `size - 1` bytes into the destination and terminates it when `size > 0`. Returns the source length. |
| [`ft_strlcat`](ft_strlcat.c) | Scans an already terminated destination and appends as much of the source as fits, leaving room for the terminator. Returns the source length plus the smaller of `size` and the original destination length, for lengths within the implementation's integer range. |

#### Allocation

| Function | Description |
| --- | --- |
| [`ft_calloc`](ft_calloc.c) | Allocates and zeroes `count * size` bytes, or returns `NULL` when `malloc` fails. The product is computed without an overflow check. |
| [`ft_strdup`](ft_strdup.c) | Allocates a copy of a null-terminated string, including its terminator, or returns `NULL` if allocation fails. |

#### Numeric parsing

| Function | Description |
| --- | --- |
| [`ft_atoi`](ft_atoi.c) | Skips leading ASCII whitespace, reads one optional sign and consecutive decimal digits, and stops at the first nondigit. Returns zero if no digits are read. |

### Additional Libft utilities

#### String construction and callbacks

| Function | Description |
| --- | --- |
| [`ft_substr`](ft_substr.c) | Allocates a substring from a zero-based offset, capped at the remaining input length. Returns an allocated empty string when the offset is at or beyond the end, or `NULL` for a null input or allocation failure. |
| [`ft_strjoin`](ft_strjoin.c) | Allocates the concatenation of two strings, or returns `NULL` if allocation fails. |
| [`ft_strtrim`](ft_strtrim.c) | Allocates a copy with leading and trailing bytes from the supplied set removed. Interior bytes are preserved. Returns `NULL` if allocation fails. |
| [`ft_split`](ft_split.c) | Splits a string at a delimiter byte, skipping empty fields. On success, returns a null-terminated array of separately allocated tokens. |
| [`ft_strmapi`](ft_strmapi.c) | Calls a function with each byte's index and value, collecting the returned characters in a new string. Returns `NULL` if allocation fails. |
| [`ft_striteri`](ft_striteri.c) | Calls a function with each byte's index and address so it can modify the supplied writable string in place. |

#### Decimal formatting

| Function | Description |
| --- | --- |
| [`ft_itoa`](ft_itoa.c) | Allocates the decimal string representation of an `int`, including a minus sign for negative values, or returns `NULL` if allocation fails. See the integer range notes below. |

#### File descriptor output

| Function | Description |
| --- | --- |
| [`ft_putchar_fd`](ft_putchar_fd.c) | Writes one character to the supplied file descriptor. |
| [`ft_putstr_fd`](ft_putstr_fd.c) | Writes a non-null string to the descriptor with one `write` call. |
| [`ft_putendl_fd`](ft_putendl_fd.c) | Writes a non-null string one byte at a time, then writes a newline. |
| [`ft_putnbr_fd`](ft_putnbr_fd.c) | Writes a signed decimal integer without a trailing newline. See the `INT_MIN` limitation below. |

## Project Structure

The repository keeps the library files at the root.

- [libft.h](libft.h) declares the public API.
- The `ft_*.c` files each implement one public function.
- The [Makefile](Makefile) lists the sources and defines the archive, cleanup, and rebuild targets.

## Build Instructions

Use an environment with `make`, `gcc`, `ar`, `rm`, and the headers `<stdlib.h>` and `<unistd.h>`. From the repository root, run `make`. The Makefile sets `CC` to `gcc` and `CFLAGS` to `-Wall -Wextra -Werror` for object compilation, then uses `ar -r` to create or update `libft.a`.

| Command | Result |
| --- | --- |
| `make` or `make all` | Builds `libft.a` through the default target. |
| `make libft.a` | Requests the archive target directly. |
| `make clean` | Removes the object files. |
| `make fclean` | Removes the object files and `libft.a`. |
| `make re` | Runs the cleanup and build targets. Use serial Make for this target. |

The Makefile tracks C source prerequisites through the implicit rules. After editing `libft.h` alone, use `make re` for a full rebuild because header dependencies are undeclared. The defined targets build a single archive, with no `bonus` target or linked-list API in this checkout.

To use the library, include `"libft.h"`, add the repository directory to the header search path, and place `libft.a` after the caller's source or object on the link command.

## Usage

### Shift a string in place

Save as `shift.c` in the repository root. This shifts the original bytes and their terminator one position to the right in the same buffer. The expected output is `#libft` followed by a newline.

```c
#include "libft.h"

int main(void)
{
    char line[32] = "libft";

    ft_memmove(line + 1, line, ft_strlen(line) + 1);
    line[0] = '#';
    ft_putendl_fd(line, STDOUT_FILENO);
    return 0;
}
```

```sh
make
gcc -Wall -Wextra -Werror -I. shift.c ./libft.a -o shift
./shift
```

### Transform a string into a new allocation

Save as `uppercase.c` in the repository root. `ft_strmapi` passes each byte to the callback and returns a new string. The caller checks the result and frees the allocation after printing it. The expected output is `LIBFT` followed by a newline.

```c
#include "libft.h"

static char uppercase_byte(unsigned int index, char byte)
{
    (void)index;
    return (char)ft_toupper((unsigned char)byte);
}

int main(void)
{
    char *result = ft_strmapi("Libft", uppercase_byte);

    if (result == NULL)
        return 1;
    ft_putendl_fd(result, STDOUT_FILENO);
    free(result);
    return 0;
}
```

```sh
make
gcc -Wall -Wextra -Werror -I. uppercase.c ./libft.a -o uppercase
./uppercase
```

## Implementation Highlights

- **Overlapping memory.** When the destination starts later in the same array, `ft_memmove` copies backward so a write cannot overwrite an unread source byte. It copies forward in the opposite direction and returns immediately for identical pointers. A nontrivial move takes O(n) time and O(1) auxiliary space. [ft_memmove.c](ft_memmove.c)
- **Bounded substring search.** `ft_strnstr` measures the needle once and calls `ft_memcmp` at each candidate position only while the remaining byte limit can fit the needle. A search with up to n candidate positions and an m-byte needle takes O(n × m + m) time in the worst case and O(1) auxiliary space. [ft_strnstr.c](ft_strnstr.c) · [ft_memcmp.c](ft_memcmp.c)
- **Token boundaries and reuse.** `ft_split` counts nonempty fields to size the pointer array, scans for token boundaries, and delegates allocation and copying to `ft_substr`. It repeats the full token count during extraction. For an n-byte input with k tokens, the repeated scans take O(n × (k + 1)) time, which can be quadratic. [ft_split.c](ft_split.c) · [ft_substr.c](ft_substr.c)
- **Decimal formatting.** `ft_itoa` counts decimal digits, reserves space for the sign and terminator, and fills the buffer from right to left using division and remainder. `ft_putnbr_fd` instead emits digits through recursive calls and `ft_putchar_fd`, using O(d) stack space for d digits. [ft_itoa.c](ft_itoa.c) · [ft_putnbr_fd.c](ft_putnbr_fd.c)

### Known limitations

- **Allocation.** If a token allocation fails, `ft_split` can leave later allocations past the first `NULL` entry. `ft_calloc` multiplies allocation sizes without checking for overflow.
- **Integer range.** `ft_atoi` accumulates in `int` without a range check. Handling `INT_MIN` in `ft_atoi`, `ft_putnbr_fd`, and `ft_itoa` depends on whether the corresponding positive magnitude fits the type used for the calculation.
- **Buffers and strings.** The pointer ordering used by `ft_memmove` is portable for ranges within the same array. `ft_strlcat` scans for a destination terminator before checking `size`. `ft_strchr` and `ft_strrchr` can miss high bytes when `char` is signed, and several string routines use `int` or `unsigned int` counters.
- **Output.** File descriptor helpers discard `write` results, so callers cannot detect errors or partial writes through these functions.

## Testing and Verification

The repository has no bundled tests or test target. Static review cross-checked all 34 public declarations against their implementations and the Makefile source list. Compilation, linking, and runtime behavior remain unverified.

For a smoke check in a supported environment, run `make` and `ar t libft.a` to inspect the archive members. Build and run the two usage examples and check their output against the expected lines above.

## Technical Skills

- Modular C interfaces with one implementation file per public function and file-local helpers.
- Pointer arithmetic, byte-wise memory access, overlap-aware copying, and null-terminated string processing.
- Manual allocation, caller-managed ownership, and indexed function-pointer callbacks.
- Decimal conversion, file descriptor output, and Make-based static archive creation.

## Author

**Eren Yıldız**
