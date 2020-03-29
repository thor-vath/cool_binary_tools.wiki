# Methods of Controlling Breakpoints

Each breakpoint has a decimal number associated with it called the *breakpoint ID*.

There are many ways to specify a breakpoint, such as by:

* virtual address
* module and routine offsets
* source file and line mode (debugging in source mode)
* on a routine (triggers when routine is entered)
* on a thread
* on an address, after a fixed number of passes
* issue commands when triggered
* on non-executable memory and watch for that location to be read or written to

Debugger commands for controlling and displaying breakpoints

| Name | Syntax | Description |
| --- | --- | --- |
| Breakpoint list | `bl` | List existing breakpoints and their current status |
| Display breakpoint commands | `.bpcmds` | List all breakpoints along with the commands used to create them |
| Breakpoint set | `bp` | Set a new breakpoint. This is immediately resolved to an address. |
| Set unresolved breakpoint | `bu` | Set a new *unresolved* breakpoint. An *unresolved* breakpoint is one that has been set for a routine name that has not been loaded. Each time application is loaded, it is checked for this routine name. If this routine apears, the debugger computes the actual coded address of the virtual breakpoint and enables the breakpoint. |
| Set symbol breakpoint | `bm` | Set new breakpoint on symbols that match a specified pattern. |
| Break on access | `ba` | Set a processor breakpoint, triggered when the memory address is written, read, or executed. |
| Breakpoint clear | `bc` | Permanently remove one or more breakpoints |
| Breakpoint disable | `bd` | Temporarily disable one or more breakpoints |
| Breakpoint enable | `be` | Re-enable one or more disabled breakpoints |
| Breakpoint renumber | `br` | Change the ID of an existing breakpoint |
| Update breakpoint | `bs` | Change the command associated with an existing breakpoint |
| Update conditional breakpoint | `bsc` | Change the condition under which an existing conditonal breakpoint occurs.

# Controlling Processes and Threads

Display process and thread information:

| Name | Syntax | Description |
| --- | --- | --- |
| Process status | `\|`, `\|PROCESSINDEX`, e.g. `\|0` | Displays status for the specified process, or for all processes that are currently debugged. |
| Thread status | `~`, `~THREADINDEX`, e.g. `~0` | Displays status for the specified thread or all threads in the current process. |

Set current process and thread:

| Name | Syntax |
| --- | --- |
| Set current process | `\|s` |
| Set current thread | `~s` |

## Freezing and Suspending Threads

The debugger can change the execution of a thread by *freezing* or *suspending* a thread. These two differ slightly, a *frozen* thread will not execute but this is a debugger-only command. The Windows OS does not honor the threads frozen status outside of the debugger.  A *suspended* thread is an OS-level context.

The treads that belong to the target process will never execute when the debugger has broken into the target. The suspend count of a thread affects the thread's behavior only when the debugger executes the process or detaches. The frozen status affects the tread's behavior only when the debugger executes the process.

### Freezing a thread

A debugger can *freeze* a thread but this is only a debugger setting, nothing in Windows recognizes the "frozen" setting. By default, all threads are unfrozen

#### Commands to freeze and unfreeze thread

| Name | Syntax | Description |
| --- | --- | --- |
| Freeze thread | `~f` e.g. `~0f` | Freezes the specified thread. |
| Unfreeze thread | `~u` e.g. `~0u` | Unfreezes the specified thread. |

### Suspending a thread

Each thread has a *suspend count* associated with it. If the *suspend count* is **one or larger** the system will not run the thread.  If the count is **zero or lower**, the system runs the thread when appropriate. Typically each thread will have a suspend count of 0 under normal operation.  When a debugger is attached, it increments the suspend count of all threads by 1. When the debugger executes the process it temporarily decrements the suspend count by 1 (to zero usually).

#### Control the suspend count

You can control the suspend count from a debugger with the command line.

##### Commands

| Name | Command | Description |
| --- | --- | --- |
| Suspend thread | `~n`, e.g. `~0n` | Suspends the execution of the specified thread (see thread identifiers) by incrementing the suspend count by one. The most common use is to increase value from 1 to 2. |
| Resume thread | `~m`, e.g. `~0m` | Resumes a specified thread (see thread identifiers) by decremeting the suspend count by one.

## Thread Syntax [user mode]

### Thread ID vs Thread Index

The **thread ID** is assigned by the Windows OS and the **thread index** is assigned by the debugger as threads are created.

### Thread Identifier

A **thread identifier** is preceded by a '~' and are often used as command prefixes. For example, to increment the suspend count on thread index 0 with the `n` command we would end `~0n`.

| Thread Identifier | Description |
| --- | --- |
| `~.` | Current thread |
| `~#` | Thread that caused the current exception or debug event |
| `~*` | All threads in the process |
| `~NUMBER` e.g. `~0` | The thread whose index is NUMBER |
| `~~[TID]` | Thread whose index ID is TID. Brackets are required and cannot add a space between the second tilde and the opening bracket. |
| `~[EXPRESSION]` | Thread whose thread ID is the integer to which the numerical expression resolves. |

## Specifying Threads and Processes in other commands

A thread specifier can be added before many other commands. 

You can add the `~e` syntax for a *thread-specific command* before many commands and extension commands. This causes the command to be executed with respect to the specified thread. This is especially useful if you want to apply a command to more than one thread.  

For example,`~*e !gle` will execute the `!gle` extension command for *every* thread that is being debugged.

## Display Memory

The `d*` command displays contents of memory in a given range.