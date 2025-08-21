# Custom Shell Implementation

**Author:** Konduri Jeevan Varma  
**Roll Number:** 22CS10038  
**GitHub:** https://github.com/muzanzackson/LinuxShell.git

## Overview

This project implements a custom Unix shell with advanced features including command history, process management, file operations, and system monitoring capabilities. The shell provides an interactive command-line interface with support for pipes, redirection, background processes, and custom built-in commands.

## Features

### Core Shell Functionality
- **Interactive Command Line Interface**: Custom prompt showing current directory
- **Command History**: Persistent command history with navigation using arrow keys
- **Signal Handling**: Proper handling of SIGINT (Ctrl+C) and SIGTSTP (Ctrl+Z)
- **Command Parsing**: Support for quoted arguments and special characters
- **Globbing**: Wildcard expansion using `*` and `?` patterns

### Built-in Commands
- `cd [directory]`: Change current directory
- `pwd`: Print current working directory
- `exit`: Exit the shell
- `history`: Display command history
- `delep <filename>`: Delete files with process lock checking
- `sb <PID> [-suggest]`: Process tree analysis and trojan detection

### Advanced Features
- **Pipe Support**: Chain multiple commands using `|`
- **I/O Redirection**: Input (`<`) and output (`>`) redirection
- **Background Processes**: Run commands in background using `&`
- **Process Management**: Kill processes locking files
- **System Monitoring**: CPU time calculation and process tree traversal

## Installation and Compilation

### Prerequisites
- Linux/Unix environment
- GCC compiler with C++11 support
- Standard POSIX libraries

### Compilation
```bash
g++ -std=c++11 -o shell shell.cpp
```

### Running the Shell
```bash
./shell
```

## Usage Examples

### Basic Commands
```bash
$ pwd
/home/user/current/directory

$ cd /path/to/directory
$ ls -la
```

### Pipes and Redirection
```bash
$ ls -la | grep txt
$ cat file.txt | wc -l
$ echo "Hello World" > output.txt
$ sort < input.txt > sorted.txt
```

### Background Processes
```bash
$ long_running_command &
$ sleep 10 &
```

### Process Management
```bash
$ delep locked_file.txt
$ sb 1234
$ sb 1234 -suggest
```

## Technical Implementation

### Key Components

#### 1. Command Input System
- Raw terminal mode for character-by-character input
- Arrow key navigation through command history
- Cursor positioning and line editing capabilities

#### 2. Command Parsing
- Tokenization with support for quoted strings
- Pipe separation and argument parsing
- Glob pattern expansion for wildcards

#### 3. Process Execution
- Fork-exec model for command execution
- Proper file descriptor management for pipes and redirection
- Signal handling for process control

#### 4. Built-in Command Implementation
- **delep**: Uses `lsof` to identify processes locking files, provides options to kill processes and delete files
- **sb**: Analyzes process trees, calculates CPU usage, and can suggest potentially malicious processes

### Data Structures
- `deque<string> history`: Stores command history with size limit
- `vector<pair<int, pair<int, double>>> v`: Process information storage for analysis
- Various temporary vectors for command parsing and execution

### Signal Handling
- **SIGINT**: Graceful interruption of input without terminating shell
- **SIGTSTP**: Ignored to prevent shell suspension
- **SIGQUIT**: Ignored for stability

## File Structure

### Core Functions
- `shell()`: Main shell loop
- `getcommand()`: Interactive command input with history
- `execute()`: Built-in command execution
- `other_cmds()`: External command execution with I/O redirection
- `split_pipes()` / `split_line()`: Command parsing functions

### Process Management Functions
- `traverseProcessTree()`: Process hierarchy analysis
- `calculate_cpu_time()`: CPU usage calculation
- `count_child()`: Child process counting
- `delep()`: File deletion with process checking

### Utility Functions
- `save_history()` / `restore_history()`: Persistent history management
- `glob()`: Wildcard pattern expansion
- `signal_handler()`: SIGINT handling during input

## Configuration

### History Management
- Maximum history size: 1000 commands
- History file: `__s_h_e_l_l__h_i_s_t_o_r_y__.txt` (in current directory)
- Automatic save/restore on shell start/exit

### Terminal Settings
- Raw mode input for advanced line editing
- ANSI escape sequences for cursor control
- Color-coded prompt (green directory path)

## Error Handling

The shell includes comprehensive error handling for:
- Invalid commands and arguments
- File access permissions
- Process execution failures
- Signal interruptions
- Memory allocation issues

## Limitations and Known Issues

1. **Complex Quoting**: Limited support for nested quotes or escape sequences
2. **Job Control**: Basic background process support without full job control
3. **Environment Variables**: Limited environment variable expansion
4. **Command Substitution**: No support for command substitution (backticks)

## Future Enhancements

- Tab completion for commands and filenames
- Advanced job control with job listing and management
- Environment variable expansion and manipulation
- Command substitution and arithmetic expansion
- Configuration file support
- Plugin architecture for custom commands

## Dependencies

- `<bits/stdc++.h>`: Standard C++ libraries
- `<sys/wait.h>`, `<sys/types.h>`, `<sys/stat.h>`: System calls
- `<fcntl.h>`, `<unistd.h>`: File and process operations
- `<glob.h>`: Wildcard expansion
- `<termios.h>`: Terminal control

## License

This project is developed as part of academic coursework. Please refer to your institution's policies regarding code sharing and usage.

---

*This shell implementation demonstrates advanced system programming concepts including process management, signal handling, and terminal I/O operations in a Unix-like environment.*
