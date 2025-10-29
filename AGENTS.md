# Agent Instructions for `Vaddio-RoboSHOT-Modules`

This document provides guidance for AI agents working on the SIMPL+ modules in this repository. Adherence to these standards is crucial for maintaining code quality, stability, and consistency.

## 1. Core SIMPL+ Best Practices (3/4-Series Processors)

The modules in this repository are designed for modern Crestron 3 and 4-Series processors. The following rules are **mandatory** to prevent system instability.

### **1.1. `THREADSAFE` is Non-Negotiable**

**Rule:** Any event handler (`PUSH`, `RELEASE`, `CHANGE`, `EVENT`) that contains a "blocking" function or a long-running loop **MUST** be declared with the `THREADSAFE` keyword.

- **Blocking Functions Include:**
  - `WAIT` (and all its variants: `CANCELWAIT`, `RETIMEWAIT`, etc.)
  - `DELAY`
  - `PULSE`
  - Any `WHILE` or `FOR` loop that could take more than a few milliseconds to complete.
  - Sockets: `SocketConnectClient`
  - Serial/Buffer: `GATHER`, `GATHERBYLENGTH`

**Reasoning:** Failure to use `THREADSAFE` will cause the entire Crestron program to freeze until the blocking operation completes. This is the primary cause of system instability and "erratic behavior."

**Example:**
```simpl+
// Incorrect - This will freeze the processor
PUSH My_Button_trig
{
    DELAY(100); // 1-second delay
    Do_Something();
}

// Correct - This runs in a separate thread
THREADSAFE PUSH My_Button_trig
{
    DELAY(100);
    Do_Something();
}
```

## 2. Code Style and Formatting Conventions

To ensure readability and maintainability, all SIMPL+ code should adhere to the following stylistic rules.

### **2.1. Use Multi-Line Blocks for Conditionals**

**Rule:** All `IF`, `ELSE IF`, and `ELSE` statements must use explicit multi-line blocks enclosed in curly braces `{...}`, even if the block contains only a single statement.

**Reasoning:** This prevents logical errors and significantly improves code readability. Single-line conditionals are forbidden.

**Example:**
```simpl+
// Incorrect
IF (x = 1) SendCommand("ONE");
ELSE SendCommand("NOT ONE");

// Correct
IF (x = 1)
{
    SendCommand("ONE");
}
ELSE
{
    SendCommand("NOT ONE");
}
```

### **2.2. Avoid Compound Conditionals**

**Rule:** Do not use compound conditional expressions with logical AND (`&&`) or OR (`||`). Instead, use nested `IF` statements for `AND` logic and `IF...ELSE IF...` chains for `OR` logic.

**Reasoning:** This is a stylistic requirement for this project to ensure maximum clarity and to avoid potential compiler-specific interpretation issues.

**Example (AND Logic):**
```simpl+
// Incorrect
IF (x = 1 && y = 2)
{
    Do_Something();
}

// Correct
IF (x = 1)
{
    IF (y = 2)
    {
        Do_Something();
    }
}
```

## 3. General Repository Procedures

### **3.1. Handling File Paths with Spaces**

**Problem:** The available tooling has difficulty handling file and directory paths that contain spaces.

**Workaround:** Before performing file operations (`read_file`, `replace_with_git_merge_diff`, etc.) on a path containing spaces:
1.  **Rename:** Use `rename_file` to temporarily rename the directory or file to a name without spaces (e.g., `"IP telnet C2N-CAMIDJ"` becomes `IP_telnet_C2N-CAMIDJ`).
2.  **Operate:** Perform all necessary file read/write operations using the temporary path.
3.  **Restore:** After all operations are complete, use `rename_file` to rename the directory or file back to its original name.

This procedure **must** be followed for all paths containing spaces to prevent errors.
