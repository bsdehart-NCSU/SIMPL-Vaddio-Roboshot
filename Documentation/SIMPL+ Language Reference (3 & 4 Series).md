# **SIMPL+ Language Reference (3 & 4 Series) \- Comprehensive Edition**

This document contains a comprehensive compilation of the SIMPL+ Language Reference, focusing on 3-Series and 4-Series processors. This version includes all functions and topics shared across processor generations and excludes only content *exclusively* applicable to 2-Series or X-Generation hardware. It has been updated to include best practices, error references, and other critical information for professional development.

## **1\. General Information**

### **Comments**

Comments are used to explain code and are ignored by the compiler.

* **Single-line comment:** // This is a comment  
* **Multi-line comment:**  
  /\*  
    This is a multi-line comment.  
    It can span several lines.  
  \*/

### **Variable Names**

Variable names must begin with a letter (a-z, A-Z) or an underscore (\_). The remaining characters can be letters, numbers (0-9), or underscores. Variable names are case-insensitive (e.g., MyVar is the same as myvar). They cannot be the same as a SIMPL+ keyword.

* **Valid:** Counter, Input\_1, \_temp\_string  
* **Invalid:** 1\_Input (starts with a number), My Var (contains a space), WAIT (is a keyword)

### **Conventions Used**

This reference uses the following conventions:

* KEYWORD: All SIMPL+ keywords are in uppercase.  
* \[parameter\]: Square brackets indicate an optional parameter.  
* {choice1 | choice2}: Curly braces and a pipe indicate a required choice between one or more items.  
* ...: An ellipsis indicates that the preceding item can be repeated.

### **Relative Path Names for Files**

When accessing files (e.g., with File Functions), paths are relative to a root directory on the processor.

* \\NVRAM\\: The non-volatile RAM disk. This is the most common location for storing persistent data.  
* \\USER\\: (3/4 Series) User-defined project directory.  
* \\HTML\\: (3/4 Series) Location for web server files.

### **Legal Information**

Refer to the original software documentation for all applicable license agreements, warranties, and trademark information.

## **2\. Best Practices & Key Pitfalls (3/4 Series)**

This section highlights the most important concepts to understand when programming for 3 and 4-Series processors.

### **1\. THREADSAFE is Mandatory**

* **The Rule:** Any event handler (PUSH, RELEASE, CHANGE, EVENT) that contains a "blocking" or "waiting" function **MUST** be declared THREADSAFE.  
* **Blocking Functions Include:**  
  * WAIT (and all CANCEL/PAUSE/RESUME/RETIME variants)  
  * DELAY  
  * PULSE  
  * GATHER / GATHERBYLENGTH  
  * SocketConnectClient (as it waits for a connection attempt)  
  * WaitForNewDisk  
  * Any long-running FOR or WHILE loop.  
* **Why:** 3/4-Series processors use a pre-emptive, multi-threaded OS. A non-THREADSAFE event runs on the main program thread. If it blocks, the *entire* program (all other SIMPL+ modules, and even SIMPL logic) will freeze until it completes. THREADSAFE spawns a new thread for the event, allowing the main program to continue running.

### **2\. Avoid Legacy Functions**

Many 2-Series functions are technically still available but are obsolete and can cause instability or unexpected behavior on 3/4-Series.

* **File Functions:** Always use the "Shared" versions. Avoid: `FileOpen`, `FileDelete`, `File_First`, `MakeDirectory` Use: `FileOpenShared`, `FileDeleteShared`, `FindFirstShared`, `MakeDirectoryShared`  
* **Socket Functions:** Always use the "Client" versions. Avoid: `SocketConnect`, `SocketDisconnect`, `SocketStatus` Use: `SocketConnectClient`, `SocketDisconnectClient`, `SocketGetStatus`  
* **Device Functions:** Never use these. They do not apply to 3/4-Series architecture. Avoid: `GetCIP`, `GetCIPDev`, `GetCresnet`, `GetCresnetDev`, `GetSlot`, `GetSlotDev`, `IsSignalDefined`, `SendCresnetPacket`, `SendPacketToCPU`, `SetCIP`, `SetCIPDev`, `SetCresnet`, `SetCresnetDev`, `SetSlot`, `SetSlotDev`  
* 

### **3\. Protect Shared Resources with CMutex**

If you have a global variable (or a file) that can be accessed by two different THREADSAFE events, you can create a "race condition" where both try to write to it at the same time, corrupting the data.

* **Solution:** Use a CMutex (Mutual Exclusion).  
  * CMutex\_Acquire(MyMutex): "Locks" the resource.  
  * ... // Safely read/write the global variable here  
  * CMutex\_Release(MyMutex): "Unlocks" the resource for other threads.

### **4\. Use TRY-CATCH for Sockets and Files**

Socket and File operations can fail for many reasons (network down, file not found, disk full). If you don't handle these errors, your program can crash.

* **Bad:** SocketHandle \= SocketConnectClient(...)  
* **Good:**  
  TRY  
  {  
    SocketHandle \= SocketConnectClient(...);  
    IF (SocketHandle \< 0\)  
      GenerateUserError("Socket connection failed: %d", SocketHandle);  
  }  
  CATCH(e)  
  {  
    GenerateUserError("Socket exception on connect: %d", e);  
  }

### **5\. Use GATHERASYNC for Serial Data**

* **Avoid GATHER:** The blocking GATHER function is inefficient. It ties up a thread just waiting for data.  
* **Use GATHERASYNC:** This is the modern, non-blocking method. It registers an EVENT handler and lets the processor work on other tasks. The EVENT is only triggered when data is ready. This is far more efficient.

### **6\. Understand Signed vs. Unsigned Math**

* **The Pitfall:** All standard INTEGER math is **unsigned**. This is a very common source of bugs.  
* **Example:**  
  * INTEGER i; i \= 5 \- 10;  
  * i will **not** be \-5. It will be 65531 (a large positive number).  
* **Solution:**  
  * Use SIGNED\_INTEGER or SIGNED\_LONG\_INTEGER for all variables involved in the calculation.  
  * Cast the operation: MySignedVar \= SIGNED\_INTEGER(5 \- 10);

## **3\. SIMPL+ Tutorial**

### **What is SIMPL+?**

SIMPL+ (SIMPL Plus) is an event-driven, procedural programming language based on C. It is designed to extend the functionality of SIMPL Windows by allowing programmers to create custom logic, handle complex data manipulation, and interface with third-party devices where standard SIMPL symbols are insufficient.

### **Using SIMPL Windows vs. SIMPL+**

* **SIMPL Windows:** A graphical, symbol-based environment. Ideal for connecting logic, defining signal flows, and building the core program structure.  
* **SIMPL+:** A code-based environment. Use it when you need:  
  * Complex string parsing or manipulation.  
  * Advanced mathematical calculations.  
  * Looping (FOR, WHILE) and complex decision-making (SWITCH).  
  * Direct TCP/IP socket communication (3/4 Series).  
  * File I/O (reading/writing data to NVRAM).  
  * Managing complex data with structures and arrays.

### **Writing Your First SIMPL+ Program**

1. **Create:** In SIMPL Windows, open the SIMPL+ editor (F11).  
2. **Define:** Add DIGITAL\_INPUT, ANALOG\_OUTPUT, STRING\_PARAMETER, etc., at the top of the file to define the "pins" on your new symbol.  
3. **Code Logic:** Write event handlers for your inputs (e.g., PUSH My\_Input, CHANGE My\_String).  
4. **Compile:** Press F12 to compile the .usp file into a .umc (user macro) or .usl (user library) file.  
5. **Insert:** In SIMPL Windows, press F5 to open the Symbol Library and find your compiled module (usually in the "User Modules" folder) to drag into your program.

### **Structure of a SIMPL+ Program**

A SIMPL+ program (.usp file) has a distinct structure:

1. **Compiler Directives:** (Optional) Instructions for the compiler, like \#DEFINE\_CONSTANT or \#USER\_LIBRARY.  
2. **Global Declarations:** Declaration of global variables, inputs, outputs, and parameters.  
3. **Function Definitions:** (Optional) User-defined functions that can be called from events.  
4. **Event Handlers:** The main logic of the program, which responds to triggers (e.g., PUSH, CHANGE).  
5. **Main Function:** (Optional) The Function Main() executes once when the program first starts, ideal for initialization.

### **Working with Data (Variables)**

Variables are containers for storing data. They must be declared with a type.

* **INTEGER:** 16-bit unsigned integer (0 to 65535).  
* **LONG\_INTEGER:** 32-bit unsigned integer (0 to 4,294,967,295).  
* **SIGNED\_INTEGER:** 16-bit signed integer (-32768 to 32767).  
* **SIGNED\_LONG\_INTEGER:** 32-bit signed integer (-2,147,483,648 to 2,147,483,647).  
* **STRING:** A variable-length array of characters. STRING MyString\[50\]; declares a string with a maximum length of 50 characters.

### **Operators, Expressions, and Statements**

* **Expression:** A combination of values, variables, and operators that results in a single value (e.g., (MyVar \+ 5\) \* 2).  
* **Statement:** A complete instruction, usually ending in a semicolon (e.g., x \= 10; or MyFunction();).

### **Controlling Program Flow (Branching)**

* **IF / ELSE IF / ELSE:** Conditionally executes code.  
* **SWITCH:** Efficiently compares one variable against multiple constant values.  
* **CSWITCH:** A case-insensitive version of SWITCH for string comparisons.

### **Controlling Program Flow (Loops)**

* **FOR:** Repeats a known number of times.  
* **WHILE:** Repeats as long as a condition is true.  
* **DO-UNTIL:** Repeats until a condition becomes true (always executes at least once).

### **Understanding Processing Order**

SIMPL+ is event-driven. Code does not run from top-to-bottom continuously. Instead, it sits idle until an event occurs (like a PUSH or CHANGE). The code inside that event handler then runs to completion, unless it hits a WAIT or DELAY, which pauses that specific event thread and allows other events to be processed.

### **Debugging**

* **PRINT:** Sends formatted text to the SIMPL Debugger (in Test Mode) or the control system console.  
* **TRACE:** (3/4 Series) A high-performance version of PRINT for debugging, enabled with \#ENABLE\_TRACE.  
* **Error Log:** Use GenerateUserError() to write messages to the processor's permanent error log.

## **4\. Language Constructs & Functions**

### **4.1. Core Concepts**

* **Expressions & Statements:** An expression (e.g., 5 \+ x) evaluates to a value. A statement (e.g., y \= 5 \+ x;) is a complete instruction.  
* **Functions Overview:** SIMPL+ provides a rich library of built-in functions for tasks like string manipulation, math, and system control. You can also write your own.  
* **Program Structure:** Code is organized into declarations, functions, and event handlers. The Main function runs once at startup.

### **4.2. Declarations**

* **ANALOG\_INPUT**: Defines an analog input (16-bit unsigned integer).  
* **ANALOG\_OUTPUT**: Defines an analog output.  
* **DIGITAL\_INPUT**: Defines a digital input (1 or 0).  
* **DIGITAL\_OUTPUT**: Defines a digital output.  
* **STRING\_INPUT**: Defines a string input. STRING\_INPUT rx$\[255\];  
* **STRING\_OUTPUT**: Defines a string output.  
* **BUFFER\_INPUT**: A special input for raw serial data, used with functions like GATHER. The size is set in SIMPL.  
* **INTEGER**: Declares a 16-bit unsigned variable.  
* **LONG\_INTEGER**: Declares a 32-bit unsigned variable.  
* **SIGNED\_INTEGER**: Declares a 16-bit signed variable.  
* **SIGNED\_LONG\_INTEGER**: Declares a 32-bit signed variable.  
* **STRING**: Declares a string variable. STRING MyString\[100\];  
* **...\_PARAMETER**: (e.g., INTEGER\_PARAMETER) Defines a parameter that is set in SIMPL and passed to the program on startup.  
* **STRUCTURE**: Defines a custom data type that groups multiple variables.  
  STRUCTURE MyDevice  
  {  
    INTEGER ID;  
    STRING Name\[20\];  
  };  
  MyDevice DeviceList\[10\]; // Creates an array of structures

* **VOLATILE / NONVOLATILE**: NONVOLATILE variables retain their value after a reboot. VOLATILE (default) do not.  
* **DYNAMIC**: Declares a variable as dynamically sizable, for use with ResizeArray(). Requires \#ENABLE\_DYNAMIC.

### **4.3. Events**

* **PUSH**: Event handler for a DIGITAL\_INPUT 0-to-1 transition.  
* **RELEASE**: Event handler for a DIGITAL\_INPUT 1-to-0 transition.  
* **CHANGE**: Event handler for a new value on an ANALOG\_INPUT or STRING\_INPUT.  
* **EVENT**: A generic event handler, often used as a callback for asynchronous functions (like GATHERASYNC) or triggered by PROCESSLOGIC.  
* **THREADSAFE**: A keyword placed before an event handler (e.g., THREADSAFE PUSH My\_Button) to ensure it runs in its own protected thread. This is **critical** for any event that contains a WAIT, DELAY, or any long-running loop or blocking function (like GATHER or SocketConnectClient). Failure to use THREADSAFE in these cases can block the entire program.  
* **Stacked Events**: If an event (e.g., PUSH) is triggered again while it is already running, the new event will be queued and executed after the current one finishes.

### **4.4. Branching & Decision Constructs**

* **IF / ELSE IF / ELSE**: Standard conditional logic.  
  IF (x \> 10\) { ... }  
  ELSE IF (x \= 10\) { ... }  
  ELSE { ... }

* **SWITCH**: Selects a block of code to run based on a matching INTEGER value.  
  SWITCH (x)  
  {  
    CASE (1): { PRINT("One"); BREAK; }  
    CASE (2): { PRINT("Two"); BREAK; }  
    DEFAULT: { PRINT("Other"); }  
  }

* **CSWITCH**: Case-insensitive SWITCH for comparing STRING values.  
  CSWITCH (Command$)  
  {  
    CASE ("ON"):  { ... BREAK; }  
    CASE ("OFF"): { ... BREAK; }  
  }

* **BREAK**: Exits the current SWITCH, FOR, WHILE, or DO-UNTIL block.  
* **CONTINUE**: Skips the rest of the current loop iteration and proceeds to the next one.

### **4.5. Looping Constructs**

* FOR: Executes a block of code a specific number of times.  
  FOR (i \= 1 TO 10\) { ... }  
* WHILE: Executes a block of code as long as a condition is true (tested at the start).  
  WHILE (x \< 100\) { ... }  
* DO ... UNTIL: Executes a block of code until a condition is true (tested at the end, so it always runs at least once).  
  DO { ... } UNTIL (x \>= 100);

### **4.6. User-Defined Functions**

* **Function Definition**: Create reusable blocks of code.  
  FUNCTION MyAdd(INTEGER a, INTEGER b)  
  {  
    RETURN (a \+ b);  
  }

* **Calling a Function**: Result \= MyAdd(10, 5);  
* **Returning a Value**: Use the RETURN keyword. A function can return INTEGER, SIGNED\_INTEGER, LONG\_INTEGER, SIGNED\_LONG\_INTEGER, or STRING.  
* **Parameters**: Can be passed ByVal (by value, a copy) or ByRef (by reference, a pointer to the original variable). ByRef allows a function to modify the original variable. ReadOnlyByRef passes by reference but prevents modification.  
  FUNCTION ModifyString(STRING ByRef MyString)  
  {  
    MyString \= "Modified";  
  }

* **Function Libraries**: You can create a .usl file (User Library) containing only functions, which can then be included in other SIMPL+ programs or SIMPL Windows.

### **4.7. System Control**

* **DELAY(time)**: Pauses the current THREADSAFE event for a specified time (e.g., DELAY(100) for 1 second). Time is in 1/100ths of a second. **Must be in a THREADSAFE event.**  
* **PULSE(time, output\_signal)**: Turns an output signal on, waits for time (in 1/100s), and then turns it off. This is a WAIT-based function and **must be in a THREADSAFE event.**  
* **PROCESSLOGIC(event\_name)**: Triggers a named EVENT handler.  
* **TERMINATEEVENT**: Stops the currently executing event thread.  
* **WaitForInitializationComplete()**: (3/4 Series) Pauses the Main function until the full control system program has finished loading.

### **4.8. Wait Events**

* **WAIT(time, condition\_signal)**: Pauses the current THREADSAFE event until the condition\_signal becomes true, or until time (in 1/100s) expires. Returns 1 if the condition was met, 0 if it timed out. **Must be in a THREADSAFE event.**  
* **CANCELWAIT(wait\_handle)**: Cancels a WAIT that is in progress. The WAIT must have been defined with a wait handle: MyWait \= WAIT(100, My\_Input);  
* **CANCELALLWAIT()**: Cancels all WAITs in the current event thread.  
* **PAUSEWAIT(wait\_handle) / RESUMEWAIT(wait\_handle)**: Pauses and resumes a specific WAIT.  
* **PAUSEALLWAIT() / RESUMEALLWAIT()**: Pauses/resumes all WAITs in the current event.  
* **RETIMEWAIT(wait\_handle, new\_time)**: Changes the timeout of a running WAIT.

### **4.9. String Formatting & Printing**

* MAKESTRING(format\_string, ...): Returns a string formatted with variables.  
  MyString \= MAKESTRING("IP: %s, Port: %d", IP\_Address, Port);  
  * **Format Specifiers:**  
    * %d: INTEGER (unsigned)  
    * %l: LONG\_INTEGER (unsigned)  
    * %s: STRING  
    * %c: Character  
    * %h: SIGNED\_INTEGER  
    * %i: SIGNED\_INTEGER  
    * %H: SIGNED\_LONG\_INTEGER  
    * %I: SIGNED\_LONG\_INTEGER  
    * %x: Hexadecimal  
* PRINT(format\_string, ...): Prints a formatted string to the console/debugger.  
  PRINT("Value is: %d\\n", MyValue);  
* **TRACE(format\_string, ...)**: (3/4 Series) High-speed version of PRINT for debugging. Requires \#ENABLE\_TRACE.  
* **String Concatenation (+)**: MyString \= "Hello" \+ " " \+ "World";  
* **String Operators**: You can use relational operators (==, \!=, \<, \>) to compare strings.

### **4.10. Data Conversion**

* **ATOI(string)**: Converts an ASCII string to an INTEGER.  
* **ATOL(string)**: Converts an ASCII string to a LONG\_INTEGER.  
* **ITOA(integer)**: Converts an INTEGER to an ASCII string.  
* **LTOA(long\_integer)**: Converts a LONG\_INTEGER to an ASCII string.  
* **HEXTOI(string) / HEXTOL(string)**: Converts a hex string to an INTEGER / LONG\_INTEGER.  
* **HEXTOSI(string) / HEXTOSL(string)**: Converts a hex string to a SIGNED\_INTEGER / SIGNED\_LONG\_INTEGER.  
* **ITOHEX(integer) / LTOHEX(long\_integer)**: Converts an INTEGER / LONG\_INTEGER to a hex string.  
* **CHR(integer)**: Returns a 1-character string from an ASCII value (e.g., CHR(65) returns "A").  
* **Datatype Conversions**: You can cast between numeric types: MyInteger \= SIGNED\_INTEGER(MySignedVar);

### **4.11. String Parsing & Manipulation**

* **LEN(string)**: Returns the length of a string.  
* **LEFT(string, n)**: Returns the leftmost n characters.  
* **RIGHT(string, n)**: Returns the rightmost n characters.  
* **MID(string, start, n)**: Returns n characters starting from start (1-based).  
* **FIND(find\_s, source\_s)**: Case-sensitive search. Returns 1-based index or 0\.  
* **FINDNOCASE(find\_s, source\_s)**: Case-insensitive search.  
* **REVERSEFIND(find\_s, source\_s)**: Case-sensitive search from the end of the string.  
* **REVERSEFINDNOCASE(find\_s, source\_s)**: Case-insensitive reverse search.  
* **REMOVE(remove\_s, source\_s)**: Removes the first occurrence of remove\_s from source\_s.  
* **REMOVEBYLENGTH(start, n, source\_s)**: Removes n characters from source\_s starting at start.  
* **UPPER(string)**: Returns an uppercase version of the string.  
* **LOWER(string)**: Returns a lowercase version of the string.  
* **GETC(string\_input)**: Gets the next character from a BUFFER\_INPUT or STRING\_INPUT.  
* **CLEARBUFFER(buffer\_input)**: Clears the contents of a BUFFER\_INPUT.  
* **SETSTRING(string, source\_string)**: Sets the value of one string to another (equivalent to string \= source\_string).  
* **RESIZESTRING(string, new\_size)**: (3/4 Series) Changes the allocated size of a DYNAMIC string.  
* **COMPARESTRINGS(s1, s2) / COMPARESTRINGSINOCASE(s1, s2)**: (3/4 Series) Advanced string comparison.

#### **Buffer Gathering Functions**

* **GATHER(delimiter, source\_buffer)**: Pauses execution (requires THREADSAFE) until delimiter is found in source\_buffer and returns the string.  
* **GATHERBYLENGTH(n, source\_buffer)**: Pauses execution (requires THREADSAFE) until n characters are received and returns them.  
* **GATHERBYLENGTHWITHDEST(n, source, dest)**: (3/4 Series) GATHERBYLENGTH that places the result in dest string.  
* **GATHERASYNC(delimiter, source, event\_handler)**: (3/ANALOG\_INPUT, STRING\_INPUT4 Series) Non-blocking. Triggers event\_handler when delimiter is found.  
* **GATHERASYNCBYLENGTH(n, source, event\_handler)**: (3/4 Series) Non-blocking. Triggers event\_handler when n characters are received.  
* **GATHER EVENTARGS**: (3/4 Series) A STRUCTURE used in the GatherAsync event handler to get information about the received data.  
* **REARMGATHERASYNC(source, event\_handler)**: (3/4 Series) Re-arms an async gather after it has triggered.  
* **REMOVEGATHERASYNC(source)**: (3/4 Series) Disables an active async gather.

### **4.12. Mathematical Functions**

* **ABS(value)**: Returns the absolute value of a signed integer.  
* **MAX(v1, v2) / MIN(v1, v2)**: Returns the max/min of two unsigned integers.  
* **SMAX(v1, v2) / SMIN(v1, v2)**: Returns the max/min of two signed integers.  
* **MULDIV(v1, v2, v3)**: Returns (v1 \* v2) / v3. Used to prevent overflow during intermediate multiplication.

### **4.13. Bit & Byte Functions**

* **BIT(value, bit\_number)**: Returns 1 or 0 for the specified bit (1-based) in value.  
* **BYTE(value, byte\_number)**: Extracts a specific byte (1-based) from value.  
* **SETBYTE(value, byte\_number, new\_byte\_value)**: Modifies a specific byte in value and returns the new value.  
* **HIGH(value) / LOW(value)**: Returns the high or low byte of a 16-bit integer.  
* **HIGHWORD(value) / LOWWORD(value)**: Returns the high or low 16-bit word of a 32-bit long integer.  
* **ROTATELEFT(value, n) / ROTATERIGHT(value, n)**: Rotates the bits of a 16-bit integer.  
* **ROTATELEFTLONG(value, n) / ROTATERIGHTLONG(value, n)**: Rotates the bits of a 32-bit long integer.  
* **UPPERCHAR(char) / LOWERCHAR(char)**: Converts a single character string between upper and lower case.

### **4.14. Time & Date Functions**

* **TIME()**: Returns the current time as a string (e.g., "14:30:00").  
* **DATE()**: Returns the current date as a string (e.g., "10/29/25").  
* **DAY()**: Returns the current day of the week as a string (e.g., "Wednesday").  
* **MONTH()**: Returns the current month as a string (e.g., "October").  
* **GETHOURNUM()**: Returns the hour (0-23).  
* **GETMINUTESNUM()**: Returns the minutes (0-59).  
* **GETSECONDSNUM()**: Returns the seconds (0-59).  
* **GETDATENUM()**: Returns the day of the month (1-31).  
* **GETMONTHNUM()**: Returns the month (1-12).  
* **GETYEARNUM()**: Returns the full year (e.g., 2025).  
* **GETDAYOFWEEKNUM()**: Returns the day of the week (1=Sunday, 7=Saturday).  
* **GETHSECONDS()**: Returns hundredths of a second (0-99).  
* **GETTICKS()**: Returns a high-resolution tick count for measuring intervals.  
* **GETDST()**: Returns 1 if Daylight Saving Time is active, 0 otherwise.  
* **GETGMTOFFSET()**: Returns the local time offset from GMT in minutes.  
* **SETCLOCK(hour, min, sec)**: Sets the system time.  
* **SETDATE(month, day, year)**: Sets the system date.  
* **SETGMTOFFSET(minutes)**: Sets the local time offset.  
* **CLOCK\_DRIVER(digital\_in)**: A helper function to easily drive 12-hour clock signals from a 24-hour time.

#### **File Time Functions (3/4 Series)**

These functions are used to get timestamp information from the FILE\_INFO structure populated by FindFirstShared / FindNext.

* **FILEDATE(FILE\_INFO)**: Returns the file's last modified date as a string.  
* **FILETIME(FILE\_INFO)**: Returns the file's last modified time as a string.  
* **FILEDAY(FILE\_INFO)**: Returns the file's last modified day of the week as a string.  
* **FILEMONTH(FILE\_INFO)**: Returns the file's last modified month as a string.  
* **FILEGETDATENUM(FILE\_INFO)**: Returns the day of the month (1-31).  
* **FILEGETMONTHNUM(FILE\_INFO)**: Returns the month (1-12).  
* **FILEGETYEARNUM(FILE\_INFO)**: Returns the full year.  
* **FILEGETHOURNUM(FILE\_INFO)**: Returns the hour (0-23).  
* **FILEGETMINUTESNUM(FILE\_INFO)**: Returns the minutes (0-59).  
* **FILEGETSECONDSNUM(FILE\_INFO)**: Returns the seconds (0-59).  
* **FILEGETDAYOFWEEKNUM(FILE\_INFO)**: Returns the day of the week (1=Sunday).

### **4.15. File Functions (3/4 Series)**

* **StartFileOperations()**: Initializes file system access. Returns a handle. **Must be called before any other file functions.**  
* **EndOfFileOperations(handle)**: Releases the file system handle.  
* **FileOpen(handle, path, mode)**: Opens a file. mode is a combination of flags (e.g., \_O\_RDONLY, \_O\_WRONLY, \_O\_CREAT, \_O\_APPEND). Returns a file pointer (\< 0 on error). **(Legacy: Use FileOpenShared)**  
* **FileOpenShared(path, mode)**: (3/4 Series) Opens a file. Returns a file pointer.  
* **FileClose(handle, fptr)**: Closes an open file.  
* **FileRead(handle, fptr, buffer, len)**: Reads len bytes into buffer. Returns bytes read.  
* **FileWrite(handle, fptr, data, len)**: Writes len bytes from data. Returns bytes written.  
* **FileSeek(handle, fptr, offset, origin)**: Moves the file pointer. origin is \_SEEK\_SET (start), \_SEEK\_CUR (current), or \_SEEK\_END (end).  
* **FileLength(handle, fptr)**: Returns the total length of the file.  
* **FileEOF(handle, fptr)**: Returns 1 if at the end of the file.  
* **FileBOF(handle, fptr)**: Returns 1 if at the beginning of the file.  
* **FileDelete(handle, path) / FileDeleteShared(path)**: Deletes a file.  
* **MakeDirectory(handle, path) / MakeDirectoryShared(path)**: Creates a new directory.  
* **RemoveDirectory(handle, path) / RemoveDirectoryShared(path)**: Removes an empty directory.  
* **FILE\_INFO Structure**: A built-in structure used with file find functions. Contains Name, Time, Date, Length, and Attribute fields.  
* **FindFirstShared(path, FILE\_INFO)**: Finds the first file matching a wildcard path (e.g., \\NVRAM\\\*.txt). Returns a find handle.  
* **FindNext(findHandle, FILE\_INFO)**: Finds the next matching file.  
* **FindClose(findHandle)**: Closes the find handle.  
* **File Attribute Functions (use with FILE\_INFO.Attribute)**:  
  * ISHIDDEN(attr): Returns 1 if file is hidden.  
  * ISREADONLY(attr): Returns 1 if file is read-only.  
  * ISDIRECTORY(attr): Returns 1 if it is a directory.  
  * ISSYSTEM(attr): Returns 1 if it is a system file.  
  * ISVOLUME(attr): Returns 1 if it is a volume label.  
* **GetCurrentDirectory(handle, buffer)**: Gets the current working directory.  
* **SetCurrentDirectory(handle, path)**: Sets the current working directory.  
* **CheckForDisk(path)**: Checks if a storage device is present at path.  
* **CheckForNVRAMDisk()**: (Legacy) Use CheckForDisk("\\NVRAM\\").  
* **WaitForNewDisk()**: Pauses execution (requires THREADSAFE) until a new disk (like a CF card) is inserted.  
* **File Read/Write Helpers**: ReadInteger, WriteInteger, ReadString, WriteString, ReadStructure, WriteStructure, etc., simplify reading/writing specific data types. These also have ...Array versions (e.g., ReadIntegerArray).

### **4.16. Array Operations**

* **Arrays**: Can be 1-dimensional (INTEGER MyArray\[10\]) or 2-dimensional (INTEGER MyArray\[10\]\[5\]).  
* **GetLastModifiedArrayIndex()**: Returns the 1-based index of the array element that triggered a CHANGE event.  
* **GetNumArrayRows(array) / GetNumArrayCols(array)**: Returns the dimensions of an array.  
* **GetNumStructureArrayCols(structure\_array)**: Returns column count for a 2D structure array.  
* **SetArray(array, value)**: Sets all elements of an array to a single value.  
* **ResizeArray(ByRef array, new\_rows, \[new\_cols\])**: (3/4 Series) Dynamically resizes a DYNAMIC array. **This is a slow operation and should be used sparingly.**  
* **ResizeStructureArray(...)**: (3/4 Series) Same as ResizeArray but for STRUCTURE arrays.

### **4.17. Ramping Functions (3/4 Series)**

Used for smooth analog value transitions.

* **RAMP\_INFO Structure**: Holds all parameters for a ramp (start/end level, time, etc.).  
* **InitializeRampInfo(RAMP\_INFO, ...)**: Helper to set up a RAMP\_INFO structure.  
* **InitializeRampInfoArray(RAMP\_INFO\_ARRAY)**: Initializes all elements in an array.  
* **CreateRamp(RAMP\_INFO)**: Starts a ramp. Returns a Ramp ID.  
* **StopRamp(Ramp ID)**: Stops a ramp in progress.  
* **IsRamping(Ramp ID)**: Returns 1 if the ramp is active.  
* **GetRampInfo(Ramp ID, RAMP\_INFO)**: Populates a structure with the ramp's current status.  
* **CompareRampsByID(ramp1\_id, ramp2\_id)**: Compares two ramps.  
* **CompareRampsByAttribute(ramp1\_info, ramp2\_info)**: Compares two ramp structures.

### **4.18. Random Number Functions**

* **RANDOM()**: Returns a random 16-bit INTEGER.  
* **RND(min, max)**: Returns a random INTEGER between min and max.  
* **SEED(value)**: Seeds the random number generator for different sequences.

### **4.19. Email Functions (3/4 Series)**

* **SendMail(to, from, subject, message)**: Sends a simple email via the processor's configured SMTP server.  
* **SendMailAdvance(...)**: Sends an email with more options (CC, BCC, etc.).  
* **SendMailWithAttachments(...)**: Sends an email with file attachments.  
* **Return Error Codes**: These functions return a status code (e.g., \_MAIL\_OK, \_MAIL\_SMTP\_SERVER\_ERROR, \_MAIL\_INVALID\_ATTACHMENT).

### **4.20. Direct Socket Access (3/4 Series)**

Provides low-level TCP/IP client and server capabilities.

* **SocketConnectClient(ip, port, protocol)**: Initiates a non-blocking TCP (protocol=0) or UDP (protocol=1) connection. Returns a socket handle.  
* **SocketDisconnectClient(handle)**: Closes the socket.  
* **SocketServerStartListen(port, max\_clients, protocol)**: Starts a TCP server.  
* **SocketServerStopListen(port, protocol)**: Stops a TCP server.  
* **SocketSend(handle, data, len)**: Sends data.  
* **SocketReceive(handle, buffer, len)**: Receives data. Returns bytes read.  
* **SocketGetStatus(handle)**: Returns the socket status (e.g., \_SOCKET\_STATUS\_CONNECTED, \_SOCKET\_STATUS\_ERROR, \_SOCKET\_STATUS\_CLIENT\_CONNECTED).  
* **Socket Helper Functions:**  
  * SocketGetAddressAsRequested(handle, STRING s): Gets the IP/Hostname that was used to connect.  
  * SocketGetPortNumber(handle): Gets the port number of the connection.  
  * SocketGetRemoteIPAddress(handle, STRING s): Gets the IP address of the remote client/server.  
  * SocketGetSenderIPAddress(handle, STRING s): For UDP, gets the IP of the last sender.  
  * SocketIsBroadcast(handle) / SocketIsMulticast(handle): Checks socket type.  
* **Obsolete Functions (Do Not Use):**  
  * SocketConnect, SocketDisconnect, SocketStatus, SocketUDP\_Enable, SocketUDP\_Disable.  
* **Error Codes**: Functions return codes like \_SOCKET\_INVALID\_HANDLE, \_SOCKET\_SEND\_BUFFER\_FULL, \_SOCKET\_CONNECTION\_TIMED\_OUT.

### **4.21. Exception Handling (3/4 Series)**

* **TRY { ... } CATCH(INTEGER e) { ... }**: Executes the TRY block. If a runtime error occurs (e.g., file or socket error), the CATCH block is executed. e contains the error code.  
* **GetExceptionCode()**: Inside a CATCH block, returns the numeric error code.  
* **GetExceptionMessage(STRING s)**: Inside a CATCH block, populates s with a string description of the error.  
* **Error Codes**: \_EXCEPTION\_FILE\_NOT\_FOUND, \_EXCEPTION\_SOCKET\_ERROR, \_EXCEPTION\_INVALID\_ARRAY\_SIZE, \_EXCEPTION\_ARRAY\_OUT\_OF\_BOUNDS, etc.

### **4.22. System Interfacing**

* **GetSeries()**: Returns 3 (3-Series) or 4 (4-Series).  
* **GetModelNumber()**: Returns the processor model number.  
* **GetProgramNumber()**: Returns the program slot number (1-10).  
* **GetSymbolInstanceName(STRING s)**: Populates s with the SIMPL+ module's instance name from SIMPL.  
* **GetSymbolReferenceName(STRING s)**: Populates s with the module's reference name from SIMPL.  
* **IsSignalDefined(INPUT signal)**: Returns 1 if an optional input is connected in SIMPL.  
* **GenerateUserError(format\_string, ...)**: Logs a "User" error to the processor error log.  
* **GenerateUserWarning(format\_string, ...)**: Logs a "User" warning.  
* **GenerateUserNotice(format\_string, ...)**: Logs a "User" notice.  
* **Legacy Functions (Do Not Use):**  
  * MakeProgramFilename(STRING s, ...)  
  * SendCresnetPacket(...)  
  * Set/GetCresnetDev, Set/GetCIPDev, Set/GetSlotDev  
  * SendPacketToCPU

### **4.23. Encoding (3/4 Series)**

* **SetEncoding({\_ENCODING\_ASCII | \_ENCODING\_UTF16})**: Sets the string encoding for the module.  
* **GetEncoding()**: Returns the current encoding.  
* **ToASCII(string) / ToUTF16(string)**: Converts a string to the specified format.  
* **Constants**: \_ENCODING\_INHERIT\_FROM\_PARENT, \_ENCODING\_INHERIT\_FROM\_PROGRAM.  
* **Conditional Compilation:**  
  * \#IF\_SERIES3 ... \#ENDIF  
  * \#IF\_SERIES4 ... \#ENDIF

### **4.24. Class Objects (3/4 Series)**

* **CEvent**: An object for creating manual/auto-reset events for thread synchronization.  
  * CEvent\_Wait(handle, timeout)  
  * CEvent\_Set(handle)  
  * CEvent\_Reset(handle)  
* **CMutex**: An object for creating a "mutual exclusion" semaphore to protect a shared resource from being accessed by two threads at the same time.  
  * CMutex\_Acquire(handle, timeout)  
  * CMutex\_Release(handle)

### **4.25. Legacy & Obsolete**

* **CEN-OEM Functions**: \_OEM\_BREAK, \_OEM\_CTS, \_OEM\_RTS, \_OEM\_STR\_IN, etc., are for interfacing with the obsolete CEN-OEM module.  
* **Obsolete\_Functions.htm Content**: The functions listed in this file are maintained for backward compatibility only. **Avoid all functions listed in this section for new 3/4-Series development.**

## **5\. Operators**

* **Arithmetic**: \+, \-, \*, /, % (Modulus)  
* **Relational**: \==, \!=, \<, \>, \<=, \>=  
* **Logical**: && (AND), || (OR), \! (NOT)  
* **Bitwise**: & (AND), | (OR), ^ (XOR), \~ (NOT), \<\< (Left Shift), \>\> (Right Shift)  
* **Operator Precedence**:  
  1. ()  
  2. \! \~ (Logical/Bitwise NOT)  
  3. \* / %  
  4. \+ \-  
  5. \<\< \>\>  
  6. \< \> \<= \>=  
  7. \== \!=  
  8. & (Bitwise AND)  
  9. ^ (Bitwise XOR)  
  10. | (Bitwise OR)  
  11. && (Logical AND)  
  12. || (Logical OR)  
  13. \= (Assignment)  
* **Numeric Formats**:  
  * INTEGER: 16-bit unsigned (0 to 65535\)  
  * SIGNED\_INTEGER: 16-bit signed (-32768 to 32767\)  
  * LONG\_INTEGER: 32-bit unsigned (0 to 4294967295\)  
  * SIGNED\_LONG\_INTEGER: 32-bit signed (-2147483648 to 2147483647\)  
* **Signed vs. Unsigned Arithmetic**: Be careful when mixing signed and unsigned types. SIMPL+ defaults to unsigned math, which can cause unexpected results (e.g., 5 \- 10 becomes a large positive number, not \-5).

## **6\. Compiler Directives**

* **\#DEFINE\_CONSTANT name value**: Creates a named constant.  
* **\#IF\_DEFINED name / \#IF\_NOT\_DEFINED name ... \#ENDIF**: Conditional compilation.  
* **\#IF\_SERIES3 / \#IF\_SERIES4 ... \#ENDIF**: (3/4 Series) Conditional compilation for a specific processor series.  
* **\#CATEGORY "My Category"**: Sets the category in the SIMPL library.  
* **\#SYMBOL\_NAME "My Symbol Name"**: Sets the default symbol name in SIMPL.  
* **\#HELP\_BEGIN ... \#HELP\_END**: Defines the help text for the symbol.  
* **\#HELP "path.htm"**: Links an external HTML file as the help.  
* **\#HINT "Hint text"**: Sets the hint text for a parameter.  
* **\#ENABLE\_DYNAMIC**: (3/4 Series) Required to use dynamic array resizing.  
* **\#ENABLE\_TRACE**: (3/4 Series) Required to use the TRACE function.  
* **\#ENABLE\_STACK\_CHECKING**: Adds runtime checks for stack overflow.  
* **\#LARGE\_STACK**: Allocates a larger stack (useful for complex/recursive functions).  
* **\#CRESTRON\_LIBRARY / \#USER\_LIBRARY**: Defines the file as a library (.usl).  
* **\#CRESTRON\_SIMPLSHARP\_LIBRARY / \#USER\_SIMPLSHARP\_LIBRARY**: (3/4 Series) For C\# libraries.  
* **\#DEFAULT\_VOLATILE / \#DEFAULT\_NONVOLATILE**: Sets the default storage type for variables.  
* **\#INCLUDEPATH "path"**: Adds a path for the compiler to find include files.  
* **\#DIGITAL\_EXPAND / \#ANALOG\_SERIAL\_EXPAND**: For creating expandable signal groups.  
* **\#PARAMETER\_PROPERTIES**: Advanced directive for setting parameter properties (e.g., visibility, bounds, list) for INTEGER\_PARAMETER, SIGNED\_INTEGER\_PARAMETER, LONG\_INTEGER\_PARAMETER, SIGNED\_LONG\_INTEGER\_PARAMETER, and STRING\_PARAMETER. This enhances how parameters appear and behave in SIMPL Windows. *(Note: This directive replaces the older \#BEGIN\_PARAMETER\_PROPS used in 2-Series).*  
  * **Syntax:**  
    \#BEGIN\_PARAMETER\_PROPERTIES \<parameter\_name1\>\[, \<parameter\_name2\>, ...\]  
        propName \= value;  
        propName \= value | value; // Use pipe '|' to combine multiple flags (like valid units)  
        propList \= {value, "Display String"}, {value, "Display String"}, ...;  
        // Other properties...  
    \#END\_PARAMETER\_PROPERTIES

  * **Key Properties:**  
    * propSigned: (Boolean: True/False) Treats an INTEGER\_PARAMETER or LONG\_INTEGER\_PARAMETER as signed within SIMPL properties (allows negative inputs).  
    * propSpin: (Boolean: True/False) Adds up/down arrows (spinner) to the parameter field in SIMPL.  
    * propShortDescription: (String) Text shown in the status bar hint in SIMPL.  
    * propDescription: (String) Text shown in the parameter properties description field.  
    * propDefaultValue: Sets the initial value displayed in SIMPL (must include unit suffix like d, h, s, %, t if applicable).  
    * propDefaultUnit: Sets the default unit SIMPL assumes if the user enters a number without a suffix (unitDecimal, unitHex, unitPercent, unitTime, unitTicks, unitInteger, unitString, unitCharacter).  
    * propValidUnits: Restricts which units are allowed for input. Use | to combine (e.g., propValidUnits \= unitDecimal | unitHex;). If omitted, all relevant units are allowed.  
    * propBounds: Sets the minimum and maximum allowed values (e.g., propBounds \= 0d, 100d;). Takes precedence over the type's natural bounds but is ignored if propList is used.  
    * propList: Creates a dropdown list in SIMPL. Each item has a value (used by the code) and a display string (seen by the user). Takes precedence over propBounds.  
  * **Units:** unitDecimal, unitHex, unitPercent, unitTime, unitTicks, unitInteger, unitString, unitCharacter.  
  * **Examples (\#PARAMETER\_PROPERTIES for 3/4 Series):**  
    * **Example 1:** Basic INTEGER parameter.  
      INTEGER\_PARAMETER val;  
      // By itself, 'val' is unsigned (0d to 65535d).  
      // SIMPL will reject values outside this range.

    * **Example 2:** Incorrect \- propDefaultUnit not in propValidUnits.  
      INTEGER\_PARAMETER val;  
      \#BEGIN\_PARAMETER\_PROPERTIES val  
          propValidUnits \= unitDecimal | unitHex;  
          propDefaultUnit \= unitPercent; // Error: unitPercent not allowed by propValidUnits  
      \#END\_PARAMETER\_PROPERTIES

    * **Example 3:** Incorrect \- propDefaultValue unit not in propValidUnits.  
      INTEGER\_PARAMETER val;  
      \#BEGIN\_PARAMETER\_PROPERTIES val  
          propValidUnits \= unitDecimal | unitHex;  
          propDefaultUnit \= unitDecimal;  
          propDefaultValue \= 25%; // Error: % unit not allowed by propValidUnits  
      \#END\_PARAMETER\_PROPERTIES

    * **Example 4:** Incorrect \- propDefaultValue too large for INTEGER\_PARAMETER.  
      INTEGER\_PARAMETER val;  
      LONG\_INTEGER\_PARAMETER val2;  
      \#BEGIN\_PARAMETER\_PROPERTIES val, val2  
          propValidUnits \= unitDecimal | unitHex;  
          propDefaultUnit \= unitDecimal;  
          propDefaultValue \= 70000d; // Error: 70000d is \> 65535d for 'val'  
      \#END\_PARAMETER\_PROPERTIES  
      // Note: This would be legal if applied only to val2.

    * **Example 5:** Valid propList.  
      INTEGER\_PARAMETER val;  
      \#BEGIN\_PARAMETER\_PROPERTIES val  
          propValidUnits \= unitDecimal | unitHex; // Still good practice to define valid units  
          propDefaultUnit \= unitDecimal;  
          propList \= {5d, "Value1"}, {6d, "Value2"};  
      \#END\_PARAMETER\_PROPERTIES  
      // Creates a dropdown in SIMPL showing "Value1 \[5d\]" and "Value2 \[6d\]".

    * **Example 6:** Valid propBounds.  
      INTEGER\_PARAMETER val;  
      \#BEGIN\_PARAMETER\_PROPERTIES val  
          propValidUnits \= unitDecimal | unitHex;  
          propDefaultUnit \= unitDecimal;  
          propBounds \= 0x25, 0x30; // Restricts input to 37d-48d (or 25h-30h).  
      \#END\_PARAMETER\_PROPERTIES

    * **Example 7:** Legal but potentially confusing units (No propValidUnits).  
      INTEGER\_PARAMETER val;  
      \#BEGIN\_PARAMETER\_PROPERTIES val  
          propDefaultUnit \= unitTime; // Default unit is seconds  
          propDefaultValue \= 8d; // Default shows as 8d (decimal)  
      \#END\_PARAMETER\_PROPERTIES  
      // Since propValidUnits is omitted, ALL units are technically allowed by SIMPL+.  
      // If the user types '5' and presses Enter, SIMPL assumes the default unit 'unitTime'  
      // and changes the value in the properties to '5s'.

    * **Example 8:** String Parameter Default and Hint.  
      STRING\_PARAMETER DeviceCode\[33\];  
      \#BEGIN\_PARAMETER\_PROPERTIES DeviceCode  
          propDefaultValue \= "MyDevice-01"; // Default string value  
          propShortDescription \= "Enter the unique device code.";  
      \#END\_PARAMETER\_PROPERTIES

* **\#PRINT\_TO\_TRACE**: Redirects PRINT function output to TRACE.  
* **\#\_MAX\_INTERNAL\_BUFFER\_SIZE value**: Sets the max buffer size for GATHER functions.  
  * **\#\_OUTPUT\_SHIFT value**: (Legacy) Shifts all output join numbers by value.  
  * **\#SKIP / \#ENDSKIP**: (Obsolete) Skips a block of code.

## **7\. Programming Environment (IDE)**

* **Target Selection**: You **must** select the "3/4-Series" target when compiling for 3-Series or 4-Series processors. This enables all modern functions (Sockets, File I/O, etc.) and generates the correct bytecode.  
* **Edit Menu**: Standard text editing features (Find, Replace, Go To, Bookmarks).  
* **Preferences**: Customize editor colors, fonts, and tab settings.

### **Compilation Files & Process**

When you compile a SIMPL+ module, several output files are generated in two key locations: the module's project folder and a temporary SPlsWork folder.  
1\. Project Directory Files (Permanent):  
These files are stored in your module's project folder and are not deleted.

* \<module\>.usp: Your SIMPL+ **U**ser **S**ource **P**rogram. This is your main source code.  
* \<module\>.usl: SIMPL+ **U**ser **L**ibrary. This is the source code for a library (if you used \#USER\_LIBRARY).  
* \<module\>.ush: SIMPL+ **U**ser **H**eader File. This file is written by the compiler and contains information for SIMPL to understand the module's inputs, outputs, and parameters.  
* \<module\>.umc: Compiled **U**ser **M**a**c**ro (for programs with inputs/outputs).  
* \<module\>.clz: Compiled C\# library.

2\. SPlsWork Directory Files (Temporary & Intermediary):  
This folder contains temporary files used during the build process.

* \<module\>.inf: SIMPL+ Module **Inf**ormation File. Remains after a successful compilation.  
* \<module\>.spl: SIMPL+ intermediary file. Remains after a successful compilation.  
* \<module\>.h: C Header file. Remains after a successful compilation.  
* \<module\>.o: Object file. Remains after a successful compilation.  
* \<module\>.c: Intermediary **C** file. This file is **deleted** after a successful compilation. *(Note: Older versions of the IDE had an option to keep this file, but modern versions do not.)*

### **Compiler Options & Behavior**

* **Compiler Options (Accessible via SIMPL+ Editor Menu)**:  
  * **Execute SIMPL+ Cross Compiler**: After target files are compiled, the cross compiler can be launched from the SIMPL+ environment. This will enable you to generate the target file that will be uploaded to the operating system. Normally, the SIMPL environment will handle this, since it is responsible for uploading the target file to the operating system. *(Note: This is generally not needed as SIMPL handles the final build)*.  
  * **Display Compile Warnings**: When selected, the compiler displays all program warnings during compile in the compile output window. The total number of warnings will always be displayed whether this option is selected or not.  
* **Optimized Recompiling**: The compiler is optimized to save time. A SIMPL+ module (.usp) is **only** compiled if the source file has been changed since the last successful compilation.  
* **Exceptions to Optimization**: This optimization does *not* apply to:  
  * SIMPL+ Libraries (.usl)  
  * Modules contained within a SIMPL Windows User Macro (.umc)  
  * These files are **always** recompiled during every build process.  
* **Forcing a Rebuild**: To force a complete re-compilation of all modules and their included libraries (bypassing the optimization), select **"Build All"** from the SIMPL+ Build Menu.

## **8\. Task Switching & Scheduling**

* **New Additions (3/4 Series)**:  
  * Direct Socket Access (SocketConnectClient, etc.)  
  * File System Access (FileOpenShared, FindFirstShared, etc.)  
  * Exception Handling (TRY/CATCH)  
  * THREADSAFE and true multi-threading.  
  * CEvent and CMutex for thread synchronization.  
  * GATHERASYNC for non-blocking buffer processing.  
  * ENABLE\_TRACE and TRACE function.  
  * ENABLE\_DYNAMIC for ResizeArray.  
  * UTF-16 encoding support.  
* **SIMPL+ Revisions**: Refer to the Crestron software release notes for a detailed revision history of the SIMPL+ compiler and language features.

## **10\. Common Errors & Warnings**

This section provides a reference for common errors you may encounter.

### **10.1. Common Runtime Errors**

* **Array out of bounds**: You tried to access MyArray\[10\] but the array was only declared as MyArray\[10\]. (Arrays are 1-based, so valid indexes are 1 to 10).  
* **String array out of bounds**: You tried to write past the declared length of a string (e.g., writing "Hello" into STRING MyString\[3\]).  
* **Full Stack / Stack overflow**: Your function calls are nested too deeply, or a function has too many local variables. Can be caused by infinite recursion. Use \#LARGE\_STACK if more space is needed.  
* **Scheduler is full**: Too many WAIT or DELAY events are active at once.  
* **Bad printf format**: The format specifier in PRINT or MAKESTRING does not match the variable type (e.g., using %d for a STRING).  
* **Library not found**: A \#USER\_LIBRARY file is missing.  
* **Rstack overflow**: Return stack overflow, usually caused by infinite recursion.  
* **Too much ram allocated**: The program has exceeded its allowed memory.

### **10.2. Common Compiler Errors & Warnings**

* **Error 1000: Syntax Error**: A general error. Look for missing semicolons ;, mismatched parentheses () or braces {}, or misspelled keywords.  
* **Error 1003: Invalid preprocessor directive**: Misspelled directive (e.g., \#DEFNE\_CONSTANT).  
* **Error 1006: Duplicate definition**: You defined the same variable or function twice.  
* **Error 1007: Type mismatch**: Trying to assign a STRING to an INTEGER (MyInteger \= "Hello";).  
* **Error 1010: Undefined identifier**: You used a variable or function that was never declared.  
* **Error 1012: Function call has too many/few parameters**: You called MyFunction(1, 2\) but it was defined as FUNCTION MyFunction(INTEGER a).  
* **Error 1300: Illegal in this context**: Trying to use a WAIT function in a non-THREADSAFE event.  
* **Error 1311: Cannot modify a ByVal or ReadOnlyByRef parameter**: Your function is trying to change a parameter that was not passed ByRef.  
* **Error 1400: CASE label must be a constant**: CASE (MyVariable): is not allowed; must be CASE (10):.  
* **Error 1500: Label not found**: (Applies to GOTO) A GOTO MyLabel; was used, but MyLabel: was never defined.  
* **Error 1605: WAIT/DELAY/PULSE/GATHER must be in THREADSAFE event**: The compiler is enforcing this critical 3/4-Series rule.  
* **Warning 1019: Variable is never used**: A helpful warning that you declared a variable but never assigned or read it.  
* **Warning 1801: Signed/unsigned mismatch**: You are mixing signed and unsigned variables, which can lead to unexpected math results.

## **11\. Example Programs**

### **Example 1: Hello, World\!**

// A digital input from the SIMPL program  
DIGITAL\_INPUT TRIG;  
// Output for the message (optional)  
STRING\_OUTPUT Console\_TX$;

// Upon the digital signal TRIG changing state, the Hello,  
// World\! message is printed to the console/debugger.  
CHANGE TRIG  
{  
  PRINT("Hello, World\!\\n");  
  // Optionally, send to output:  
  // Console\_TX$ \= "Hello, World\!\\n";  
}

// Main is only called once when the system starts up or is reset.  
FUNCTION MAIN()  
{  
  PRINT("Main Starts\!\\n");  
  // Optionally, send to output:  
  // Console\_TX$ \= "Main Starts\!\\n";  
}

### **Example 2: 8-Level Pesa Switcher Command Formatter**

\#SYMBOL\_NAME "Pesa Switcher \- 8 Levels"  
\#HINT "Creates Pesa CPU-Link H command for Switching"

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  DIGITAL, ANALOG and SERIAL INPUTS and OUTPUTS  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
// Digital trigger from the SIMPL program \- this sends the command  
// string out.  
DIGITAL\_INPUT TRIG;

// Analogs for the output and 8 levels of the switcher from the  
// SIMPL program.  
ANALOG\_INPUT OUTPUT, LEVEL1, LEVEL2, LEVEL3, LEVEL4, LEVEL5, LEVEL6, LEVEL7, LEVEL8;

// The output string that is to be sent from the SIMPL+ program to  
// the SIMPL program to the switcher.  
STRING\_OUTPUT COMMAND$;

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  Global Variables  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
INTEGER I, COUNT, CKSLOW, CKSHI;  
STRING PESABUF\[30\]; // Buffer to hold formatted command before checksum

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  Event Handlers  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
PUSH TRIG  
{  
  // Format command which stores the switcher command in a  
  // temporary buffer. A Command looks like H{out}{l1}{l2}...{l8}  
  // {2 byte checksum}\\r\\n where {out} and {l1}..{l8} are 3  
  // digit ASCII bytes with leading 0s. An example is  
  // H001001002003004005006007008{checksum}\\r\\n

  MAKESTRING(PESABUF,"H%03d%03d%03d%03d%03d%03d%03d%03d%03d",  
             OUTPUT, LEVEL1, LEVEL2, LEVEL3, LEVEL4, LEVEL5, LEVEL6,  
             LEVEL7, LEVEL8);

  COUNT \= 0; // Checksum count initialized to 0\.  
  // Add each byte in the string to the running count.  
  FOR(I \= 1 TO LEN(PESABUF))  
  {  
    COUNT \= COUNT \+ BYTE(PESABUF, I);  
  }

  // The checksum is computed by taking the COUNT and throwing  
  // away all but the lower byte. The upper nibble \+ '0' is the  
  // high order checksum byte, the lower nibble \+ '0' is the low  
  // order checksum byte.

  // Compute the low nibble character of the checksum.  
  CKSLOW \= (COUNT & 0x0F) \+ '0';  
  // Compute the high nibble character of the checksum.  
  CKSHI \= ((COUNT & 0xF0) \>\> 4\) \+ '0';

  // Send the command with checksum and CRLF to the COMMAND$ output  
  // to be routed to the switcher via the SIMPL program.  
  MAKESTRING(COMMAND$, "%s%s%s\\r\\n", PESABUF, CHR(CKSHI), CHR(CKSLOW));  
}

### **Example 3: Computing Days in Month (Using Function)**

\#SYMBOL\_NAME "Compute Number of Days in a Month"  
ANALOG\_INPUT MONTH\_IN; // Input month number (1-12)  
ANALOG\_INPUT YEAR\_IN;  // Input year (needed for leap year check)  
ANALOG\_OUTPUT DAYS\_OUT; // Output number of days

// Function to calculate days in a given month and year  
FUNCTION GetDaysInMonth(INTEGER Month, INTEGER Year)  
{  
  INTEGER Days;

  SWITCH (Month)  
  {  
    CASE(4, 6, 9, 11): // April, June, September, November  
    {  
       Days \= 30;  
       BREAK;  
    }  
    CASE(2): // February  
    {  
      // Check for leap year: Divisible by 4,  
      // unless divisible by 100 but NOT by 400\.  
      IF (((Year % 4 \= 0\) && (Year % 100 \!= 0)) || (Year % 400 \= 0))  
        Days \= 29; // Leap year  
      ELSE  
        Days \= 28; // Common year  
      BREAK;  
    }  
    DEFAULT: // All other months (Jan, Mar, May, Jul, Aug, Oct, Dec)  
    {  
      Days \= 31;  
    }  
  }  
  RETURN(Days);  
}

// Update output when month or year input changes  
CHANGE MONTH\_IN  
{  
  DAYS\_OUT \= GetDaysInMonth(MONTH\_IN, YEAR\_IN);  
}

CHANGE YEAR\_IN  
{  
  DAYS\_OUT \= GetDaysInMonth(MONTH\_IN, YEAR\_IN);  
}

// Optional: Initialize on startup  
FUNCTION Main()  
{  
   WAITFORINITIALIZATIONCOMPLETE(); // Wait for parameters to load  
   DAYS\_OUT \= GetDaysInMonth(MONTH\_IN, YEAR\_IN);  
}

### **Example 4: Computing Days in Month (Using Function Library)**

**File 1: My Date Functions.usl** (Save this as a User Library)  
\#CRESTRON\_LIBRARY // Or \#USER\_LIBRARY if preferred

// Function to calculate days in a given month and year  
// (Same function as in Example 3\)  
FUNCTION GetDaysInMonth(INTEGER Month, INTEGER Year)  
{  
  INTEGER Days;

  SWITCH (Month)  
  {  
    CASE(4, 6, 9, 11): // April, June, September, November  
    {  
       Days \= 30;  
       BREAK;  
    }  
    CASE(2): // February  
    {  
      // Check for leap year: Divisible by 4,  
      // unless divisible by 100 but NOT by 400\.  
      IF (((Year % 4 \= 0\) && (Year % 100 \!= 0)) || (Year % 400 \= 0))  
        Days \= 29; // Leap year  
      ELSE  
        Days \= 28; // Common year  
      BREAK;  
    }  
    DEFAULT: // All other months (Jan, Mar, May, Jul, Aug, Oct, Dec)  
    {  
      Days \= 31;  
    }  
  }  
  RETURN(Days);  
}

**File 2: Days in Month Module.usp** (Save this as a User Module)