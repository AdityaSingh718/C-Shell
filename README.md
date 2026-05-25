# C-Shell

![Language](https://img.shields.io/badge/Language-C-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Linux%20/%20macOS-lightgrey.svg)
![Build](https://img.shields.io/badge/Build-Make-orange.svg)

## 🚀 Overview

**C-Shell** is a fully functional, custom POSIX-compliant Unix shell built entirely from scratch in C. 

I developed this project to gain a deeper, hands-on understanding of operating system internals, process execution, inter-process communication (IPC), and signal management. Instead of relying on existing command-line interfaces, this shell implements its own parser, execution environment, and suite of custom built-in commands natively using system calls.

It features robust background job management, I/O redirection, piping, and custom signal handling, offering a seamless and responsive command-line experience.

## ✨ Features

- **AST-Based Parsing:** Transforms input into an Abstract Syntax Tree (AST) to easily process chained commands, pipelines, and operators.
- **Process Management:** Supports executing process in both the foreground and background (`&`).
- **Pipelining & Redirection:** Implements standard input/output and append redirections along with standard piping support.
- **Custom Native Built-ins:**
  - `hop` – Specialized directory navigation (similar to `cd`).
  - `reveal` – File details and directory listing (similar to `ls`).
  - `log` – An interactive command history tracker.
  - `activities` – Displays a list of currently running and stopped background processes.
  - `ping` – Send specific signals to processes.
  - `fg` / `bg` – Bring jobs to the foreground or send them to the background.
- **Signal Handling:** Safely intercepts and resolves interrupt/stop signals like `SIGINT` (Ctrl+C) and `SIGTSTP` (Ctrl+Z) without killing the base shell.

## 🛠️ Tech Stack

- **Language:** C99
- **API:** POSIX.1-2008 / System Calls (`fork`, `execvp`, `waitpid`, `dup2`, `pipe`, `sigaction`)
- **Build System:** Make

## 🏗️ Architecture & How It Works

1. **Input & Prompt (`input.c`, `prompt.c`)**: Dynamically loads real-time system details (User/Host, working directory) and reads raw user input safely.
2. **Lexing & Parsing (`parser.c`)**: Tokenizes the raw C-string and delegates nodes into an Abstract Syntax Tree (AST). It groups arguments, identifies command separators or pipes, and isolates I/O redirection file-descriptors.
3. **Execution (`executor.c`, `shell.c`)**: Traverses the AST.
    - If the node is a built-in, it defers to that specific modularized code.
    - Otherwise, it uses `fork()`, wiring up `pipe()` file descriptors or `dup2` as necessary, and calls `execvp()` to execute binaries out of the `$PATH`.
4. **Job Control & Signals (`signals.c`, `builtin_jobs.c`)**: Listens for asynchronous interrupts mapping PID process groups so that children can be gracefully suspended and continued independently of the terminal shell session.

## 📦 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AdityaSingh718/C-Shell.git
   cd C-Shell
   ```

2. **Build the project:**
   ```bash
   make
   ```

3. **Run the shell:**
   ```bash
   ./shell.out
   ```

## 🎮 Usage Examples

Navigate directories:
```bash
> hop /var/log
> hop ~
```

List files with custom reveal command:
```bash
> reveal -l -a
```

Run long computations in background:
```bash
> sleep 10 &
[1] 12345
```

Review and manage current processes:
```bash
> activities
[1] 12345 Running (sleep 10)
> ping 9 12345   # Sends SIGKILL (signal 9) to PID 12345
```

## 📂 Project Structure

```text
C-Shell/
├── Makefile                # Build configurations and targets
├── include/                # Header files declaring structs and module interfaces
│   ├── parser.h            # AST definitions and token parsing
│   ├── executor.h          # Process execution logic
│   ├── signals.h           # Custom SIGINT/SIGTSTP interrupt handlers
│   └── builtin_*.h         # Specific interfaces for our custom commands
└── src/                    # Implementation files
    ├── shell.c             # Application entry point and AST evaluation
    ├── parser.c            # Command-line lexical analysis
    └── builtin_*.c         # Modularized built-in actions
```

## 🧠 Challenges & Implementation Details

- **Zombie Process Cleanup:** Managing child lifetimes was tricky. I implemented a continuous evaluation loop utilizing non-blocking `waitpid(..., WNOHANG)` to safely reap processes terminating concurrently in the background without halting the main terminal thread.
- **AST Generation:** Unlike a simple array-of-strings parser, writing a recursive AST tokenizer required careful pointer, struct, and memory allocation management but provided a tremendously simpler execution phase for complex piped commands.
- **Terminal Control:** Working with process grouping (`setpgid()`, `tcsetpgrp()`) taught me exactly how Job Control works from the inner workings of a terminal driver context, making sure that `Ctrl+C` affects only foreground processes and not the shell instance itself.

## 🔭 Future Improvements

- Arrow-key navigation (up/down) to traverse the `log` history interactively.
- Tab auto-completion for system paths and global binaries.
- Support for logical operators (`&&` and `||`).
- Expand custom environment variable mapping natively within the parser step.
