# FileScript Language Documentation

###### *27 November 2026.*

**FileScript** (`.fssc`) is a lightweight, interpreted scripting language written in Python, designed for file system automation, Windows system administration tasks, basic control flow, and inline Python interoperability.

*Created by zxcheese.*

---

## Table of Contents
1. [Getting Started](#getting-started)
2. [Syntax & Comments](#syntax--comments)
3. [Variables & Data Types](#variables--data-types)
4. [Arithmetic & Expressions](#arithmetic--expressions)
5. [Input & Output](#input--output)
6. [Control Flow](#control-flow)
7. [Functions & Execution Control](#functions--execution-control)
8. [File System Operations](#file-system-operations)
9. [System & OS Commands (Windows)](#system--os-commands-windows)
10. [Python Interoperability & Imports](#python-interoperability--imports)
11. [Error Handling](#error-handling)

---

## Getting Started

### Running a FileScript File
FileScript source files use the `.fssc` extension. Pass the path to your `.fssc` script as a command-line argument to the interpreter:

```bash
python FileScript.py script.fssc
```

### Interactive Mode (REPL)
Running the interpreter without any arguments launches an interactive shell where you can execute commands line by line:

```bash
python FileScript.py
```

---

## Syntax & Comments

- **Line-by-line execution:** Each instruction must be placed on its own line.
- **Strings:** String literals must be enclosed in double quotes (`"..."`) or single quotes (`'...'`).
- **Comments:** Lines starting with `$` (separated by a space) are treated as comments and ignored by the interpreter.

```text
$ This is a comment in FileScript
var greeting "Hello, World!"
println greeting
```

---

## Variables & Data Types

FileScript supports dynamic typing with four core primitive types: **Integer**, **Float**, **String**, and **Boolean** (`True` / `False`).

### Declaring Variables (`var`)
```text
var <variable_name> <value_or_command>
```
**Examples:**
```text
var name "zxcheese"
var age 20
var pi 3.14
var is_admin True
var total count 10 + 5
```

### Type Casting (`int`, `float`, `string`, `bool`)
Convert an existing variable into another type and store the result in a target variable (can overwrite the same variable):

```text
int <target_var> <source_var>
float <target_var> <source_var>
string <target_var> <source_var>
bool <target_var> <source_var>
```
**Example:**
```text
input "Enter a number: " user_input
int num user_input
```

---

## Arithmetic & Expressions

### `count`
Performs arithmetic operations between two numbers or numeric variables.

```text
count <operand1> <operator> <operand2>
```
- **Supported Operators:** `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division), `^` (bitwise XOR on integers).

**Example:**
```text
var a 10
var b count a * 5
println b
```

### `return`
Evaluates a built-in command or retrieves a variable's value.
```text
return <command_or_variable> [args...]
```

---

## Input & Output

### `println`
Prints the value of a variable or the output of a built-in command to the console. *(Note: `println` requires a variable name or command, not a raw string literal).*

```text
println <variable_name | command [args...]>
```
**Example:**
```text
var msg "Task completed."
println msg
println ls "."
```

### `input`
Reads a line of text from standard input into a variable, with an optional prompt.

```text
input <target_var>
input "<prompt_text>" <target_var>
input <prompt_var> <target_var>
```
**Example:**
```text
input "Enter filename: " fname
```

---

## Control Flow

### Conditional Statements (`if` / `else` / `endif`)
Evaluates a comparison between two values or variables.
- **Supported Comparison Operators:** `==`, `!=`, `<`, `>`, `<=`, `>=`

```text
if <left> <operator> <right>
    $ code if true
else
    $ code if false
endif
```
**Example:**
```text
var score 85
if score >= 50
    var status "Passed"
else
    var status "Failed"
endif
println status
```

### Loops (`while` / `endwhl` / `break`)
Repeats a block of code while a condition remains true.

```text
while <left> <operator> <right>
    $ loop body
endwhl
```
- **`break <levels | all>`:** Exits out of `N` nested loops, or `all` active loops.

**Example:**
```text
var counter 0
while counter < 5
    println counter
    var counter count counter + 1
    if counter == 3
        break 1
    endif
endwhl
```

### `pass`
A no-operation (no-op) placeholder command. Takes no arguments.

---

## Functions & Execution Control

### Defining & Calling Functions (`fnc` / `endfnc`)
Define reusable blocks of FileScript commands.

```text
fnc <function_name> [arg1 arg2 ...]
    $ function body
endfnc
```
To call a defined function:
```text
<function_name> [arg1 arg2 ...]
```

### `exec`
Dynamically executes a string or variable containing a single line of FileScript code.
```text
exec "<command_string>"
exec <variable_containing_code>
```

### `always` & `enough`
Controls command execution during skipped conditional blocks:
- **`always <command_name>`:** Registers a command so it executes even inside a `False` `if`-branch (like `endif` does by default).
- **`enough <command_name>`:** Removes a command from the `always` execution list.

---

## File System Operations

| Command | Syntax | Description |
| :--- | :--- | :--- |
| **`create`** | `create file "<path>" "<content>"` | Creates a new file and writes initial content (fails if file exists). |
| | `create dir "<path>"` | Creates a new directory. |
| **`open`** | `open "<path>" <target_var>` | Reads the entire UTF-8 content of a file into `<target_var>`. |
| **`write`** | `write "<path>" "<content>"` | Overwrites a file with new string or variable content. |
| **`add`** | `add "<path>" "<content>"` | Appends string or variable content to an existing file. |
| **`remove`** | `remove "<path>"` | Deletes a file or recursively deletes a directory (`shutil.rmtree`). |
| **`ls`** | `ls "<path>" [file \| dir]` | Returns a list of directory contents. Optional filter: `file` or `dir`. |
| **`?exist`** | `?exist "<path>"` | Returns `True` if the file or directory exists, `False` otherwise. |

*(Note: Most file commands accept either quoted string paths/content or existing variable names).*

**Example:**
```text
var exists ?exist "config.txt"
if exists == False
    create file "config.txt" "default=1"
endif
open "config.txt" cfg_data
println cfg_data
```

---

## System & OS Commands (Windows)

FileScript includes built-in utilities tailored for Windows automation and administration:

### `wait`
Pauses script execution for a specified number of seconds (supports floats and variables).
```text
wait <seconds | variable | command>
```

### `run`
Opens a file or launches an executable using its default associated Windows application (`os.startfile`).
```text
run "<file_path>"
run <path_variable>
```

### `OpenLink`
Opens a URL in the default web browser.
```text
OpenLink "https://github.com"
OpenLink <url_variable>
```

### `root`
Takes ownership (`takeown`) and grants full permissions (`icacls`) to the current user and Administrators for a target file or directory. *(Requires elevated/Administrator privileges).*
```text
root file "<path>"
root dir "<path>"
```

### `AutoReg`
Adds a script or executable to the Windows Registry startup key (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).
```text
AutoReg "<executable_path>" "<registry_entry_name>"
AutoReg self "<registry_entry_name>"
```
*(Using `self` registers the currently running `.fssc` script path).*

### `reboot`
Schedules a Windows system restart after `<seconds>` seconds (`shutdown /r /t`).
```text
reboot <seconds | variable>
```

---

## Python Interoperability & Imports

### Inline Python (`python` / `endpy`)
Embed raw Python code directly inside a `.fssc` file.

```text
python
import math
print("Square root of 16 is:", math.sqrt(16))
endpy
```
- Use `global <var> = <val>` inside a `python` block to assign values back into FileScript's variable scope.

### Importing Modules (`import`)
Import and execute external FileScript (`.fssc`) or Python (`.py`) files:
```text
import "utils.fssc"
import "helper.py"
```
*(Note: `.py` modules are resolved relative to the `FileScript.py` interpreter directory and executed in the global scope).*

---

## Error Handling

### Raising Custom Errors (`error`)
Manually trigger an exception with a custom message:
```text
error <ErrorType> "<message>"
```
**Supported `<ErrorType>` values:**
- `SyntaxError`
- `KeyError`
- `FileNotFoundError`
- `ModuleNotFoundError`
- `RuntimeError`
- `NameError`
- `ValueError`
- `FileExistError`

**Example:**
```text
var check ?exist "important.dat"
if check == False
    error FileNotFoundError "Critical data file is missing!"
endif
```
