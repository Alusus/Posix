# Posix

[[عربي]](README.ar.md)

Alusus bindings for POSIX functions used to manage processes, file descriptors, pipes, signals, clocks, file change
notifications, and Unix domain sockets.
The library is a thin layer over the C library: each function maps directly to its POSIX
counterpart, so the usual POSIX semantics (return values, `errno`, etc.) apply.

The library targets Linux. The values of the constants match Linux, and `prctl` and the inotify functions are only
available on Linux.

## Adding to the Project

```
import "Apm";
Apm.importPackage("Alusus/Posix@1.0");
```

## Example

The following example forks a child process that sends a message to its parent through a pipe:

```
import "Srl/Console";
import "Srl/String";
import "Apm";
Apm.importPackage("Alusus/Posix@1.0");
use Srl;

func main {
    def fds: array[Int[32], 2];
    if Posix.pipe(fds~ptr) != 0 return;

    // Flush buffered output so it is not duplicated in the child.
    Posix.flush(0);

    var pid: Int[32] = Posix.fork();
    if pid < 0 return;

    if pid == 0 {
        // Child: write the message then exit immediately.
        Posix.close(fds(0));
        var msg: CharsPtr = "Hello from the child process!";
        Posix.writeAll(fds(1), msg, String.getLength(msg));
        Posix.close(fds(1));
        Posix.exitNow(0);
    }

    // Parent: read until end of file.
    Posix.close(fds(1));
    def buf: array[Char, 256];
    def received: String;
    while true {
        var count: ArchInt = Posix.read(fds(0), buf~ptr, 255);
        if count <= 0 break;
        received.append(buf~ptr, count);
    }
    Posix.close(fds(0));

    def status: Int[32];
    Posix.waitpid(pid, status~ptr, 0);
    Console.print("Parent received: %s\n", received.buf);
}

main();
```

More examples can be found in the [Examples](Examples) folder:

* [pipe.alusus](Examples/pipe.alusus): Communicating between a parent and a child process through a pipe.
* [exec.alusus](Examples/exec.alusus): Running an external program and capturing its output using `dup`,
  `execvp`, and `poll`.
* [signals.alusus](Examples/signals.alusus): Ignoring signals, non-blocking waits, and killing a child process.
* [process_info.alusus](Examples/process_info.alusus): Process id, working directory, `prctl`, and `dup`.
* [file_changes.alusus](Examples/file_changes.alusus): Watching a folder for changes with inotify, and measuring time
  with `getClockTime`.
* [unix_socket.alusus](Examples/unix_socket.alusus): A Unix socket server and client in two processes, with the
  waiting status helpers.
* [file_positions.alusus](Examples/file_positions.alusus): Opening, reading and seeking files, how a descriptor
  inherited through `fork` shares its position, and finding a descriptor's file with `readLink`.

## Running the Tests

The [Examples/test_all.alusus](Examples/test_all.alusus) script runs all the examples (English and Arabic) and
compares their output against `Examples/expected_result.output`. To run it against the local copy of the library,
link the repository into the examples' local package folder first:

```
cd Examples
mkdir -p .apm/Alusus
ln -s "$(pwd)/.." ".apm/Alusus/Posix@1.0"
alusus test_all.alusus
```

## Constants

### Standard File Descriptors

| Name     | Value | Description            |
|----------|-------|------------------------|
| `STDIN`  | 0     | Standard input.        |
| `STDOUT` | 1     | Standard output.       |
| `STDERR` | 2     | Standard error output. |

### Poll Events

Used with the `events` and `revents` fields of `PollFd`.

| Name      | Value | Description                                          |
|-----------|-------|------------------------------------------------------|
| `POLLIN`  | 1     | There is data to read.                               |
| `POLLERR` | 8     | An error condition occurred (only in `revents`).     |
| `POLLHUP` | 16    | The other end hung up (only in `revents`).           |

### Signals

| Name      | Value | Description                                                         |
|-----------|-------|---------------------------------------------------------------------|
| `SIGHUP`  | 1     | Sent when the terminal hangs up. Often used to ask a process to reload. |
| `SIGINT`  | 2     | Sent by the terminal on Ctrl+C.                                     |
| `SIGKILL` | 9     | Kills the process. Cannot be caught or ignored.                     |
| `SIGPIPE` | 13    | Sent when writing to a pipe that has no readers.                    |
| `SIGTERM` | 15    | Asks the process to terminate. Can be caught to exit gracefully.     |

### Signal Handler Values

Used as the `handler` argument of `signal`.

| Name      | Value | Description                          |
|-----------|-------|--------------------------------------|
| `SIG_DFL` | 0     | Use the default action of the signal. |
| `SIG_IGN` | 1     | Ignore the signal.                    |

### Wait Options

| Name      | Value | Description                                                        |
|-----------|-------|--------------------------------------------------------------------|
| `WNOHANG` | 1     | Makes `waitpid` return immediately if no child has exited yet.     |

### Process Control Options (Linux only)

| Name               | Value | Description                                                                 |
|--------------------|-------|-----------------------------------------------------------------------------|
| `PR_SET_PDEATHSIG` | 1     | Used with `prctl` to set the signal sent to this process when its parent dies. |
| `PR_SET_CHILD_SUBREAPER` | 36 | Used with `prctl` (with 1 as the argument) to make this process adopt its orphaned descendants, so it can wait for them. |

### File Descriptor Control

Used with `fcntl`.

| Name         | Value | Description                                                          |
|--------------|-------|----------------------------------------------------------------------|
| `F_GETFD`    | 1     | Gets the descriptor's flags (e.g. `FD_CLOEXEC`).                     |
| `F_SETFD`    | 2     | Sets the descriptor's flags.                                         |
| `F_GETFL`    | 3     | Gets the file status flags (e.g. `O_NONBLOCK`).                      |
| `F_SETFL`    | 4     | Sets the file status flags.                                          |
| `FD_CLOEXEC` | 1     | Closes the descriptor when the process runs another program with `execvp`. |
| `O_NONBLOCK` | 2048  | Makes reads and writes return right away instead of blocking.       |

### Opening Files

Flags for `open`, combined with `|`.

| Name        | Value  | Description                                                        |
|-------------|--------|--------------------------------------------------------------------|
| `O_RDONLY`  | 0      | Opens the file for reading only.                                   |
| `O_WRONLY`  | 1      | Opens the file for writing only.                                   |
| `O_RDWR`    | 2      | Opens the file for reading and writing.                            |
| `O_CREAT`   | 64     | Creates the file if it doesn't exist, with the permissions given in `mode`. |
| `O_TRUNC`   | 512    | Empties the file if it exists and is opened for writing.           |
| `O_APPEND`  | 1024   | Makes every write go to the end of the file.                       |
| `O_CLOEXEC` | 524288 | Sets `FD_CLOEXEC` on the new descriptor.                           |

### Seeking

Where `seek` counts the offset from.

| Name       | Value | Description                       |
|------------|-------|-----------------------------------|
| `SEEK_SET` | 0     | The start of the file.            |
| `SEEK_CUR` | 1     | The current position.             |
| `SEEK_END` | 2     | The end of the file.              |

### Clocks

Used with `getClockTime`.

| Name              | Value | Description                                                           |
|-------------------|-------|-----------------------------------------------------------------------|
| `CLOCK_REALTIME`  | 0     | The system's wall clock time.                                         |
| `CLOCK_MONOTONIC` | 1     | Time since an arbitrary point, unaffected by changes to the system clock. Use it to measure intervals. |

### File Change Notifications (Linux only)

Flags for `inotifyInit`, and events for `inotifyAddWatch` and `InotifyEvent.mask`.

| Name             | Value      | Description                                                       |
|------------------|------------|-------------------------------------------------------------------|
| `IN_NONBLOCK`    | 2048       | `inotifyInit` flag: reading returns right away if no event is pending. |
| `IN_CLOEXEC`     | 524288     | `inotifyInit` flag: closes the descriptor on `execvp`.            |
| `IN_MODIFY`      | 0x2        | A file was modified.                                              |
| `IN_ATTRIB`      | 0x4        | A file's attributes changed.                                      |
| `IN_CLOSE_WRITE` | 0x8        | A file opened for writing was closed.                             |
| `IN_MOVED_FROM`  | 0x40       | A file was moved out of the folder.                               |
| `IN_MOVED_TO`    | 0x80       | A file was moved into the folder.                                 |
| `IN_CREATE`      | 0x100      | A file or folder was created in the folder.                       |
| `IN_DELETE`      | 0x200      | A file or folder was deleted from the folder.                     |
| `IN_DELETE_SELF` | 0x400      | The watched folder itself was deleted.                            |
| `IN_MOVE_SELF`   | 0x800      | The watched folder itself was moved.                              |
| `IN_Q_OVERFLOW`  | 0x4000     | Events were lost because too many were pending (only in events).  |
| `IN_IGNORED`     | 0x8000     | The watch was removed (only in events).                           |
| `IN_ONLYDIR`     | 0x1000000  | Only watch the path if it's a folder.                             |
| `IN_ISDIR`       | 0x40000000 | The event is about a folder (only in events).                     |

### Sockets

| Name          | Value | Description                                      |
|---------------|-------|--------------------------------------------------|
| `AF_UNIX`     | 1     | The Unix domain socket family, for `socket`.     |
| `SOCK_STREAM` | 1     | A connection-oriented stream socket, for `socket`. |

## Types

### PollFd

```
class PollFd {
    def fd: Int[32];
    def events: Int[16];
    def revents: Int[16];
}
```

Describes a file descriptor to watch using `poll`. Equivalent to POSIX `struct pollfd`.

* `fd`: The file descriptor to watch.
* `events`: The events to watch for (e.g. `POLLIN`).
* `revents`: Filled by `poll` with the events that actually occurred.

### TimeSpec

```
class TimeSpec {
    def sec: Int[64];
    def nsec: Int[64];
}
```

A point in time, in seconds and nanoseconds. Equivalent to POSIX `struct timespec`. Filled by `getClockTime`.

### InotifyEvent

```
class InotifyEvent {
    def wd: Int[32];
    def mask: Word[32];
    def cookie: Word[32];
    def len: Word[32];
}
```

The fixed part of an event read from an inotify descriptor. Equivalent to Linux `struct inotify_event`. A read can
return several events, each followed by `len` bytes holding the null terminated name of the file the event is about
(padded with zeros), so the next event starts `InotifyEvent~size + len` bytes after the current one.

* `wd`: The watch descriptor returned by `inotifyAddWatch`.
* `mask`: The events that occurred, e.g. `IN_CREATE`, possibly with `IN_ISDIR`.
* `cookie`: Connects the `IN_MOVED_FROM` and `IN_MOVED_TO` events of the same move.
* `len`: The length of the name that follows, including padding. 0 if the event is about the watched folder itself.

### UnixSocketAddress

```
class UnixSocketAddress {
    def family: Word[16];
    def path: array[Char, 108];
}
```

The address of a Unix domain socket. Equivalent to Linux `struct sockaddr_un`. Fill it with
`makeUnixSocketAddress`, and pass its pointer and `UnixSocketAddress~size` to `bind` and `connect`.

A path that starts with a zero byte is in Linux's abstract namespace: it isn't a file, and it's released as soon as
its socket is closed.

## Functions

### fork

```
func fork(): Int[32];
```

Creates a new child process by duplicating the calling process. Equivalent to POSIX `fork`.

Returns 0 in the child process, the process id of the child in the parent process, or -1 on failure.

It is recommended to call `flush(0)` before forking so that output buffered by the parent is not
written twice. The child should end using `exitNow` rather than returning normally.

### pipe

```
func pipe(fds: ptr[array[Int[32]]]): Int[32];
```

Creates a unidirectional pipe. Equivalent to POSIX `pipe`.

* `fds`: Pointer to an array of two integers. On success `fds(0)` receives the read end and `fds(1)`
  receives the write end of the pipe.

Returns 0 on success, -1 on failure.

### read

```
func read(fd: Int[32], buf: ptr, count: ArchWord): ArchInt;
```

Reads up to `count` bytes from a file descriptor into a buffer. Equivalent to POSIX `read`.

* `fd`: The file descriptor to read from.
* `buf`: The buffer to receive the data.
* `count`: The maximum number of bytes to read.

Returns the number of bytes read, 0 at end of file, or -1 on failure. Note that no null terminator is
added to the buffer.

### write

```
func write(fd: Int[32], buf: ptr, count: ArchWord): ArchInt;
```

Writes up to `count` bytes from a buffer to a file descriptor. Equivalent to POSIX `write`.

* `fd`: The file descriptor to write to.
* `buf`: The data to write.
* `count`: The number of bytes to write.

Returns the number of bytes actually written, which may be less than `count`, or -1 on failure. Use
`writeAll` to write the entire buffer.

### writeAll

```
func writeAll(fd: Int[32], buf: CharsPtr, count: ArchInt): Bool;
```

Writes the whole buffer to a file descriptor, retrying after partial writes. This is a helper function
provided by this library, not a POSIX function.

* `fd`: The file descriptor to write to.
* `buf`: The data to write.
* `count`: The number of bytes to write.

Returns `true` if all the data was written, `false` if a write fails.

### close

```
func close(fd: Int[32]): Int[32];
```

Closes a file descriptor. Equivalent to POSIX `close`.

Returns 0 on success, -1 on failure.

### dup

```
func dup(fd: Int[32]): Int[32];
func dup(oldFd: Int[32], newFd: Int[32]): Int[32];
```

The first form duplicates a file descriptor using the lowest unused descriptor number. Equivalent to POSIX
`dup`.

The second form makes `newFd` a copy of `oldFd`, closing `newFd` first if needed. Equivalent to POSIX `dup2`.
This is commonly used to redirect the standard input or output of a child process, for example
`dup(fds(1), STDOUT)`.

Both forms return the new file descriptor, or -1 on failure.

### poll

```
func poll(fds: ptr[array[PollFd]], count: ArchWord, timeout: Int[32]): Int[32];
```

Waits for events on a set of file descriptors. Equivalent to POSIX `poll`.

* `fds`: Pointer to an array of `PollFd` records describing the descriptors and events to watch.
* `count`: The number of records in `fds`.
* `timeout`: Maximum time to wait in milliseconds. A negative value waits indefinitely, and 0 returns
  immediately.

Returns the number of records with non-zero `revents`, 0 on timeout, or -1 on failure.

### kill

```
func kill(pid: Int[32], sig: Int[32]): Int[32];
```

Sends a signal to a process. Equivalent to POSIX `kill`.

* `pid`: The id of the target process.
* `sig`: The signal to send, e.g. `SIGKILL`.

Returns 0 on success, -1 on failure.

### waitpid

```
func waitpid(pid: Int[32], status: ptr[Int[32]], options: Int[32]): Int[32];
```

Waits for a child process to change state. Equivalent to POSIX `waitpid`.

* `pid`: The id of the child to wait for, or -1 to wait for any child.
* `status`: Pointer to receive the status of the child. Can be 0 if the status is not needed. If the child
  exited normally `(status >> 8) & 0xff` holds its exit code; if it was killed by a signal `status & 0x7f`
  holds the signal number.
* `options`: 0 to block until the child changes state, or `WNOHANG` to return immediately.

Returns the id of the child whose state changed, 0 if `WNOHANG` was given and no child has changed
state yet, or -1 on failure.

### execvp

```
func execvp(file: CharsPtr, argv: ptr[array[CharsPtr]]): Int[32];
```

Replaces the current process image with a new program, searching for it in the directories listed
in the `PATH` environment variable. Equivalent to POSIX `execvp`.

* `file`: The name or path of the program to run.
* `argv`: Pointer to a null terminated array of arguments. By convention the first argument is the
  name of the program.

This function only returns on failure, in which case it returns -1.

### exitNow

```
func exitNow(code: Int[32]);
```

Terminates the current process immediately without running exit handlers or flushing stdio buffers.
Equivalent to POSIX `_exit`. This is the recommended way to end a child process created by `fork`.

* `code`: The exit code of the process.

### flush

```
func flush(stream: ptr): Int[32];
```

Flushes a stdio output stream. Equivalent to C `fflush`.

* `stream`: The stream to flush, or 0 to flush all output streams.

Returns 0 on success, or -1 on failure.

### signal

```
func signal(sig: Int[32], handler: ArchWord): ArchWord;
```

Sets the handler of a signal. Equivalent to POSIX `signal`.

* `sig`: The signal number, e.g. `SIGPIPE`.
* `handler`: `SIG_DFL`, `SIG_IGN`, or the address of a handler function of type
  `func (Int[32])` cast to `ArchWord`.

Returns the previous handler, or -1 on failure.

### prctl

```
func prctl(option: Int[32], arg: ArchWord): Int[32];
```

Performs operations on the calling process. Equivalent to Linux `prctl`. Linux only.

* `option`: The operation to perform, e.g. `PR_SET_PDEATHSIG`.
* `arg`: The argument of the operation. For `PR_SET_PDEATHSIG` this is the signal to send to this
  process when its parent dies.

Returns 0 on success (for most options), or -1 on failure.

### getpid

```
func getpid(): Int[32];
```

Returns the id of the calling process. Equivalent to POSIX `getpid`.

### chdir

```
func chdir(path: CharsPtr): Int[32];
```

Changes the current working directory of the process. Equivalent to POSIX `chdir`.

Returns 0 on success, -1 on failure.

### getcwd

```
func getcwd(buf: CharsPtr, size: ArchWord): CharsPtr;
```

Gets the current working directory of the process. Equivalent to POSIX `getcwd`.

* `buf`: The buffer to receive the path.
* `size`: The size of the buffer in bytes.

Returns `buf` on success, or 0 on failure (e.g. if the buffer is too small).

### fcntl

```
func fcntl(fd: Int[32], command: Int[32], arg: ArchInt): Int[32];
```

Performs an operation on a file descriptor. Equivalent to POSIX `fcntl`.

* `fd`: The file descriptor.
* `command`: The operation, e.g. `F_GETFD` or `F_SETFD`.
* `arg`: The operation's argument, e.g. the new flags for `F_SETFD`. Ignored by the get operations.

Returns the requested value for the get operations, 0 on success for the others, or -1 on failure.

### setCloseOnExec

```
func setCloseOnExec(fd: Int[32]): Bool;
```

Sets the `FD_CLOEXEC` flag of a file descriptor, so programs started with `execvp` don't inherit it. This is a helper
function provided by this library, not a POSIX function.

Returns `true` on success.

### getClockTime

```
func getClockTime(clockId: Int[32], time: ptr[TimeSpec]): Int[32];
```

Gets the time of a clock. Equivalent to POSIX `clock_gettime`.

* `clockId`: The clock, e.g. `CLOCK_MONOTONIC`.
* `time`: Receives the time.

Returns 0 on success, -1 on failure.

### unlink

```
func unlink(path: CharsPtr): Int[32];
```

Deletes a name from the file system, e.g. a file or a socket file. Equivalent to POSIX `unlink`.

Returns 0 on success, -1 on failure.

### open

```
func open(path: CharsPtr, flags: Int[32]): Int[32];
func open(path: CharsPtr, flags: Int[32], mode: Word[32]): Int[32];
```

Opens a file. Equivalent to POSIX `open`.

* `flags`: How to open the file, e.g. `O_RDONLY`, or `O_WRONLY | O_CREAT | O_TRUNC`.
* `mode`: The permissions of a file created with `O_CREAT`, e.g. `0o644`.

Returns the new file descriptor, or -1 on failure. Each call makes a new open file, with its own position, unlike a
descriptor copied with `dup` or inherited through `fork`, which shares its position with the original.

### seek

```
func seek(fd: Int[32], offset: Int[64], whence: Int[32]): Int[64];
```

Moves the read and write position of a file. Equivalent to POSIX `lseek`.

* `whence`: Where `offset` counts from: `SEEK_SET`, `SEEK_CUR`, or `SEEK_END`.

Returns the new position from the start of the file, or -1 on failure. `seek(fd, 0, SEEK_CUR)` gets the current
position.

### readLink

```
func readLink(path: CharsPtr, buf: ptr, size: ArchWord): ArchInt;
```

Reads the target of a symbolic link. Equivalent to POSIX `readlink`.

Returns the number of bytes written to `buf`, or -1 on failure. The target isn't null terminated, so leave room for the
terminator and add it. On Linux, `/proc/self/fd/<fd>` is a link to the file that a descriptor refers to.

### Waiting Status Helpers

```
func didExit(status: Int[32]): Bool;
func getExitCode(status: Int[32]): Int[32];
func wasSignaled(status: Int[32]): Bool;
func getTermSignal(status: Int[32]): Int[32];
```

Decode the status filled by `waitpid`. Equivalent to the POSIX macros `WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED` and
`WTERMSIG`.

* `didExit`: Whether the child exited normally, e.g. by returning from its main function or calling `exitNow`.
* `getExitCode`: The child's exit code, if `didExit` is true.
* `wasSignaled`: Whether the child was terminated by a signal.
* `getTermSignal`: The signal that terminated the child, if `wasSignaled` is true.

### inotifyInit

```
func inotifyInit(flags: Int[32]): Int[32];
```

Creates an inotify instance for watching files and folders for changes, and returns a descriptor for reading its
events. Equivalent to Linux `inotify_init1`. Linux only.

* `flags`: 0, or a combination of `IN_NONBLOCK` and `IN_CLOEXEC`.

Returns the descriptor, or -1 on failure. Read `InotifyEvent` records from it with `read`, and close it with `close`.

### inotifyAddWatch

```
func inotifyAddWatch(fd: Int[32], path: CharsPtr, mask: Word[32]): Int[32];
```

Starts watching a file or folder, or changes the events watched for it. Equivalent to Linux `inotify_add_watch`.
Linux only. A folder's watch reports events about the files and folders directly in it, but not in its subfolders.

* `fd`: The descriptor returned by `inotifyInit`.
* `path`: The file or folder to watch.
* `mask`: The events to watch for, e.g. `IN_CLOSE_WRITE | IN_CREATE`.

Returns a watch descriptor, which identifies the watch in events, or -1 on failure. Watching the same path again
returns the same watch descriptor.

### inotifyRmWatch

```
func inotifyRmWatch(fd: Int[32], wd: Int[32]): Int[32];
```

Stops a watch. Equivalent to Linux `inotify_rm_watch`. Linux only. An `IN_IGNORED` event is generated for it.

Returns 0 on success, -1 on failure.

### socket

```
func socket(domain: Int[32], type: Int[32], protocol: Int[32]): Int[32];
```

Creates a socket. Equivalent to POSIX `socket`.

* `domain`: The socket family, e.g. `AF_UNIX`.
* `type`: The socket type, e.g. `SOCK_STREAM`.
* `protocol`: 0 for the default protocol of the family and type.

Returns the socket's descriptor, or -1 on failure.

### bind

```
func bind(fd: Int[32], address: ptr, addressSize: Word[32]): Int[32];
```

Gives a socket an address. Equivalent to POSIX `bind`. For a Unix socket, this creates the socket file, which must
not exist already, so remove a stale one with `unlink` first.

* `fd`: The socket.
* `address`: Pointer to the address, e.g. a `UnixSocketAddress`.
* `addressSize`: The address's size in bytes, e.g. `UnixSocketAddress~size`.

Returns 0 on success, -1 on failure.

### listen

```
func listen(fd: Int[32], backlog: Int[32]): Int[32];
```

Makes a bound socket accept connections. Equivalent to POSIX `listen`.

* `fd`: The socket.
* `backlog`: The number of connections that can wait to be accepted.

Returns 0 on success, -1 on failure.

### accept

```
func accept(fd: Int[32], address: ptr, addressSize: ptr[Word[32]]): Int[32];
```

Waits for a connection on a listening socket, and returns a new descriptor for it. Equivalent to POSIX `accept`.

* `fd`: The listening socket.
* `address`: Receives the address of the connecting socket. Can be 0.
* `addressSize`: The size of `address` on input, and the address's size on output. Can be 0 if `address` is 0.

Returns the connection's descriptor, or -1 on failure.

### connect

```
func connect(fd: Int[32], address: ptr, addressSize: Word[32]): Int[32];
```

Connects a socket to a listening socket. Equivalent to POSIX `connect`.

* `fd`: The socket.
* `address`: Pointer to the address to connect to.
* `addressSize`: The address's size in bytes.

Returns 0 on success, -1 on failure.

### makeUnixSocketAddress

```
func makeUnixSocketAddress(path: CharsPtr, address: ref[UnixSocketAddress]): Bool;
```

Fills a Unix socket address with a file path. This is a helper function provided by this library, not a POSIX
function.

Returns `false` if the path is too long. Unix socket paths are limited to 107 bytes.

## License

Copyright (C) 2026 Sarmad Khalid Abdullah

This project is licensed under the GNU Lesser General Public License v3.0 (LGPL-3.0).
See the `COPYING` and `COPYING.LESSER` files for details.

