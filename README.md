# get_next_line 📖

*This project has been created as part of the 42 curriculum by rolorenz.*

---

## 📌 What is get_next_line?

`get_next_line` is a C function that reads exactly **one line** from a file descriptor every time it's called. Call it again — it picks up right where it left off. Wrap it in a loop — you get the full file, line by line, until it returns `NULL`.

```c
char *get_next_line(int fd);
```

Simple signature. Surprisingly deep implementation. 🧠

This is one of the most useful things you'll build at 42 — you'll end up reusing GNL in future projects like **minishell**, **pipex**, and others. Understanding it properly now will save you hours of pain later. Trust the process. 💪

---

## 🧠 The Core Idea

The problem: `read()` doesn't care about newlines. It just grabs `n` bytes and stops. If your buffer is 42 bytes and the line is only 10, `read()` will overshoot and grab the start of the next line too.

**The solution: a `static` variable that remembers the leftover between calls.** 🔁

```
📂 File: "Hello, World!\nLine 2!\nLine 3\n"

Call 1 → read() grabs: "Hello, World!\nLine 2"
         → returns:    "Hello, World!\n"   ✅
         → stores:     "Line 2"            💾

Call 2 → leftover has: "Line 2"
         → read() grabs: "!\nLine 3\n"
         → returns:    "Line 2!\n"         ✅
         → stores:     "Line 3\n"          💾

Call 3 → leftover has: "Line 3\n"
         → returns:    "Line 3\n"          ✅
         → stores:     ""                  💾

Call 4 → nothing left, EOF
         → returns:    NULL                🏁
```

---

## 📁 Project Structure

```
get_next_line/
├── get_next_line.h              # 🗂️  Header, includes, BUFFER_SIZE macro
├── get_next_line.c              # 🔧  Mandatory — single fd implementation
├── get_next_line_utils.c        # 🛠️  String helpers (strjoin, strchr, etc.)
├── get_next_line_bonus.h        # 🗂️  Bonus header (OPEN_MAX array)
├── get_next_line_bonus.c        # ⭐  Bonus — multiple fd implementation
└── get_next_line_utils_bonus.c  # 🛠️  Bonus helpers
```

---

## ⚙️ How It Works — Step by Step

The implementation is split across four key functions:

### 🔵 `get_next_line(int fd)` — the entry point

```c
char *get_next_line(int fd)
{
    static char *buffer;
    char        *line;

    if (fd < 0 || BUFFER_SIZE <= 0 || read(fd, 0, 0) < 0)
        return (NULL);
    buffer = read_file(fd, buffer);
    if (!buffer)
        return (NULL);
    line = ft_line(buffer);
    buffer = ft_next(buffer);
    return (line);
}
```

Validates inputs, fills the buffer via `read_file`, extracts the current line with `ft_line`, then updates the leftover with `ft_next`. 🎯

---

### 🔵 `read_file(int fd, char *res)` — the read loop

Keeps calling `read()` and appending results to `res` using `ft_free` (which wraps `ft_strjoin` + `free`), stopping as soon as a `\n` is found or EOF is reached.

```c
while (byte_read > 0)
{
    byte_read = read(fd, buffer, BUFFER_SIZE);
    // ... error check
    res = ft_free(res, buffer);       // join + free old res
    if (ft_strchr(buffer, '\n'))
        break;                        // found a newline, stop reading 🎯
}
```

---

### 🔵 `ft_line(char *buffer)` — extract the current line

Scans `buffer` up to the first `\n` (inclusive) and allocates a new string for just that line. This is what gets returned to the caller. 📤

---

### 🔵 `ft_next(char *buffer)` — save the leftover

Finds the `\n` in `buffer`, then copies everything **after** it into a new string. This becomes the new static `buffer` for the next call. If there's nothing after the `\n`, frees the buffer and returns `NULL`. 💾

---

## ⭐ Bonus — Multiple File Descriptors

The bonus version supports reading from **several file descriptors simultaneously** without losing track of where you are in each one. 🤯

The trick? Instead of a single static pointer, use an **array** indexed by file descriptor number:

```c
// Mandatory 🔵
static char *buffer;           // one buffer for one fd

// Bonus ⭐
static char *buffer[OPEN_MAX]; // one buffer per fd — up to system max!
```

Each `fd` gets its own slot in `buffer[fd]`, so reading from fd 3, then fd 7, then fd 3 again all works perfectly without any cross-contamination. 🧹

```c
// Bonus version
buffer[fd] = read_file(fd, buffer[fd]);
line = ft_line(buffer[fd]);
buffer[fd] = ft_next(buffer[fd]);
```

The logic is identical — just indexed by `fd` instead of a single pointer. Elegant. 😎

---

## 🔣 BUFFER_SIZE — The Compile-Time Knob

`BUFFER_SIZE` controls how many bytes `read()` fetches at once. You set it at compilation with `-D`:

```bash
gcc get_next_line.c get_next_line_utils.c -D BUFFER_SIZE=42 -o my_program
```

| BUFFER_SIZE | Effect |
|---|---|
| `1` | One byte per `read()` call — painfully slow, great for edge case testing 🐌 |
| `42` | Balanced, the classic 42 choice ✅ |
| `9999` | Few reads, fast on large files, more memory per call 🚀 |

> ⚠️ Your implementation **must** handle any valid positive `BUFFER_SIZE`. Evaluators will test `1`, large values, and everything in between. If it only works for one size, it doesn't work.

---

## 🚀 Usage

### Clone the repo

```bash
git clone https://github.com/lorojors/get_next_line.git
cd get_next_line
```

### Compile with your project

GNL is not a standalone binary — you compile it alongside your code:

```bash
# Mandatory (single fd)
gcc main.c get_next_line.c get_next_line_utils.c -D BUFFER_SIZE=42 -o my_program

# Bonus (multiple fds)
gcc main.c get_next_line_bonus.c get_next_line_utils_bonus.c -D BUFFER_SIZE=42 -o my_program
```

### Example — read a file line by line

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
    int     fd;
    char    *line;

    fd = open("file.txt", O_RDONLY);
    if (fd < 0)
        return (1);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);   // 🔴 always free — GNL malloc's every line
    }
    close(fd);
    return (0);
}
```

### Example — bonus: two files at once ⭐

```c
#include "get_next_line_bonus.h"

int main(void)
{
    int   fd1 = open("file1.txt", O_RDONLY);
    int   fd2 = open("file2.txt", O_RDONLY);
    char  *line;

    // Interleave reads across two fds — works perfectly! 🎉
    line = get_next_line(fd1); printf("fd1: %s", line); free(line);
    line = get_next_line(fd2); printf("fd2: %s", line); free(line);
    line = get_next_line(fd1); printf("fd1: %s", line); free(line);

    close(fd1);
    close(fd2);
    return (0);
}
```

---

## 💡 For 42 Students — Key Concepts to Nail 🎓

### 🔑 `static` variables
A `static` local variable is initialised **once** (to `NULL`) and retains its value across function calls. This is not magic — it's just memory that persists beyond the function's stack frame. The entire project is built on this one concept. Understand it fully.

### 🔑 `read()` — the syscall behind everything
```c
ssize_t read(int fd, void *buf, size_t count);
```
- Returns bytes actually read (can be **less** than `count` — don't assume otherwise!)
- Returns `0` at end of file 🏁
- Returns `-1` on error ❌

The check `read(fd, 0, 0) < 0` in `get_next_line()` is an elegant way to pre-validate the fd without consuming any data.

### 🔑 The `ft_free` pattern — join and free 🔄
```c
char *ft_free(char *buffer, char *buf)
{
    char *temp = ft_strjoin(buffer, buf);
    free(buffer);
    return (temp);
}
```
This pattern — join two strings, free the old one, return the new combined one — is used to grow the accumulated buffer without leaking memory. Study why `buffer` must be freed before returning `temp`, and what happens if `ft_strjoin` fails.

### 🔑 Memory management 🧹
Every `malloc` needs a `free`. Use `valgrind` religiously:
```bash
valgrind --leak-check=full --track-origins=yes ./my_program
```
Zero leaks = happy evaluator. 😌

### 🔑 Edge cases to handle 🧨

| Scenario | Expected behaviour |
|---|---|
| `fd < 0` | Return `NULL` immediately |
| `BUFFER_SIZE <= 0` | Return `NULL` immediately |
| `read()` returns `-1` | Free everything, return `NULL` |
| Empty file (0 bytes) | Return `NULL` on first call |
| Last line with no `\n` | Return the line anyway, no trailing newline |
| File is only `\n` characters | Return `"\n"` per call |
| Very large `BUFFER_SIZE` | Must work correctly ✅ |
| `BUFFER_SIZE = 1` | Must work correctly ✅ |

---

## 🧪 Testing

### Quick manual tests

```bash
# Create a test file
printf "line one\nline two\nno newline at end" > test.txt

# Test with BUFFER_SIZE = 1 (the brutal test 😅)
gcc get_next_line.c get_next_line_utils.c main.c -D BUFFER_SIZE=1 -o gnl && ./gnl

# Test with large buffer
gcc get_next_line.c get_next_line_utils.c main.c -D BUFFER_SIZE=9999 -o gnl && ./gnl

# Check for leaks
valgrind --leak-check=full ./gnl
```

### Community testers 🔗

- [gnlTester by Tripouille](https://github.com/Tripouille/gnlTester) — thorough, widely used ⭐
- [42cursus-gnl-tests](https://github.com/mrjvs/42cursus-gnl-tests)

> ✅ **Rule of thumb:** if it passes `BUFFER_SIZE=1` and `BUFFER_SIZE=9999` with zero leaks — you're in great shape. 💪

---

## 📚 Resources

- `man 2 read` — the most important man page for this project
- `man 3 malloc` / `man 3 free` — your best friends 🤝
- `man 2 open` — file descriptors, flags, `O_RDONLY`
- `man limits.h` — where `OPEN_MAX` comes from (bonus)
- 42 subject PDF in the repo

---

## ⚖️ A Note for Fellow 42 Students

This repo is here as a **reference** 🫡 — to help you understand the approach, the four-function architecture, the `ft_free` join-and-free pattern, and the bonus `buffer[OPEN_MAX]` trick.

Read it, understand it, then **close this tab and write your own**. The evaluations and future projects will immediately expose any gaps. The struggle is the point. 💪

Good luck, and may your leaks be zero. 🧹✨

---

*This project has been created as part of the 42 curriculum by rolorenz.*
