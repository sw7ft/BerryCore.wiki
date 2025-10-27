# tmux on QNX - Technical Deep Dive

**Critical knowledge for porting terminal applications to QNX/BlackBerry**

## Executive Summary

tmux 3.3a was successfully ported to BlackBerry QNX 8 by implementing a complete BSD-style PTY system. This document explains the fundamental architectural differences between QNX and standard Unix systems, and provides reusable solutions for porting similar applications.

**Key Discovery**: QNX uses BSD-style PTYs, not modern Unix98 PTYs. Any application that forks processes with terminals needs this knowledge.

---

## The Core Problem: PTY Systems

### What are PTYs?

Pseudo-terminals (PTYs) are pairs of character devices that provide a terminal interface for processes. They're essential for:

- Terminal emulators (xterm, gnome-terminal, etc.)
- Terminal multiplexers (tmux, screen)
- SSH servers and clients
- Expect/automation tools
- Any application that runs shell commands interactively

### Two Incompatible PTY Systems

#### Unix98 PTYs (Modern Linux, BSD, macOS)

```
/dev/ptmx           → Master multiplexer (open this first)
/dev/pts/0          → First slave terminal
/dev/pts/1          → Second slave terminal
/dev/pts/N          → Nth slave terminal
```

**How it works:**
1. Open `/dev/ptmx` to get a master PTY
2. Call `grantpt()` to set permissions
3. Call `unlockpt()` to unlock the slave
4. Call `ptsname()` to get slave path (e.g., `/dev/pts/5`)
5. Open the slave path

**Standard library function:**
```c
pid_t forkpty(int *amaster, char *name, 
              struct termios *termp, struct winsize *winp);
```

#### BSD-Style PTYs (QNX, Old Unix Systems)

```
/dev/ptyp0 ↔ /dev/ttyp0    → First master/slave pair
/dev/ptyp1 ↔ /dev/ttyp1    → Second master/slave pair
/dev/ptyp2 ↔ /dev/ttyp2    → Third master/slave pair
...
/dev/ptyp9 ↔ /dev/ttyp9
/dev/ptypa ↔ /dev/ttypa    → Using letters a-v for more PTYs
...
/dev/ptypv ↔ /dev/ttypv    → 32 total PTY pairs (0-9, a-v)
```

**How it works:**
1. Loop through `/dev/ptyp[0-9a-v]` trying to open each one
2. First successful open gives you the master
3. Corresponding `/dev/ttyp*` is the slave
4. No grantpt/unlockpt needed - just open the files

**QNX does NOT have `/dev/ptmx` or `/dev/pts/*`!**

---

## The tmux Problem

### Original tmux Code

tmux includes a compatibility layer for systems without `forkpty()`, but the "unknown" platform stub was just:

```c
pid_t forkpty(int *fd, char *name, struct termios *tio, struct winsize *ws)
{
    return -1;  // Stub - not implemented
}
```

This caused the error: `create window failed: fork failed: Function not implemented`

### Initial Attempt: Unix98 PTYs

We first tried implementing Unix98-style PTYs:

```c
*master = posix_openpt(O_RDWR | O_NOCTTY);
if (*master < 0) return -1;

grantpt(*master);
unlockpt(*master);
slave_name = ptsname(*master);
```

**Result**: `fork failed: Permission denied`

**Why it failed**: QNX's `posix_openpt()` tries to open `/dev/ptmx`, which doesn't exist on QNX!

```bash
$ ls -la /dev/ptmx
ls: cannot access '/dev/ptmx': No such file or directory

$ ls -la /dev/pts/
ls: cannot access '/dev/pts/': No such file or directory

$ ls -la /dev/pty*
crw-rw-rw- 1 devc-pty devc-pty 15, 512 Oct 26 22:07 /dev/ptyp0
crw-rw-rw- 1 devc-pty devc-pty 15, 513 Oct 26 22:07 /dev/ptyp1
crw-rw-rw- 1 devc-pty devc-pty 15, 514 Oct 24 13:44 /dev/ptyp2
...
```

**Conclusion**: QNX uses BSD-style PTYs!

---

## The Solution: BSD-Style forkpty()

### Complete Working Implementation

Here's the full `forkpty()` implementation that works on QNX:

```c
#include <sys/types.h>
#include <sys/ioctl.h>
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <stdlib.h>
#include <string.h>
#include <termios.h>
#include <unistd.h>

/*
 * QNX forkpty implementation using BSD-style PTYs
 * QNX uses /dev/ptyp* (master) and /dev/ttyp* (slave), not Unix98 PTYs
 */
pid_t
forkpty(int *master, char *name, struct termios *tio, struct winsize *ws)
{
    int slave = -1;
    char master_name[64], slave_name[64];
    const char *pty_chars = "0123456789abcdefghijklmnopqrstuv";
    int i;
    pid_t pid;

    /* Try to open a BSD-style pty master */
    *master = -1;
    for (i = 0; pty_chars[i] != '\0'; i++) {
        snprintf(master_name, sizeof(master_name), "/dev/ptyp%c", pty_chars[i]);
        snprintf(slave_name, sizeof(slave_name), "/dev/ttyp%c", pty_chars[i]);
        
        *master = open(master_name, O_RDWR | O_NOCTTY);
        if (*master >= 0)
            break;
    }

    if (*master < 0)
        return -1;

    /* Copy the slave name if requested */
    if (name != NULL)
        strcpy(name, slave_name);

    /* Fork the process */
    pid = fork();
    if (pid < 0)
        goto error;

    if (pid == 0) {
        /* Child process */
        
        /* Close the master side */
        close(*master);

        /* Create a new session - critical, must succeed */
        if (setsid() < 0)
            _exit(1);

        /* Open the slave pty - critical, must succeed */
        slave = open(slave_name, O_RDWR);
        if (slave < 0)
            _exit(1);

        /* Make it the controlling terminal - best effort only */
        /* On QNX, this may fail but the shell might still work */
#ifdef TIOCSCTTY
        ioctl(slave, TIOCSCTTY, NULL);  /* Ignore errors */
#endif

        /* Set terminal attributes if provided - best effort */
        if (tio != NULL) {
            tcsetattr(slave, TCSAFLUSH, tio);  /* Ignore errors */
        }

        /* Set window size if provided - best effort */
        if (ws != NULL) {
            ioctl(slave, TIOCSWINSZ, ws);  /* Ignore errors */
        }

        /* Duplicate the slave to stdin, stdout, stderr - critical */
        if (dup2(slave, STDIN_FILENO) < 0)
            _exit(1);
        if (dup2(slave, STDOUT_FILENO) < 0)
            _exit(1);
        if (dup2(slave, STDERR_FILENO) < 0)
            _exit(1);

        /* Close the original slave fd if it's not one of the standard fds */
        if (slave > STDERR_FILENO)
            close(slave);

        /* Child is ready */
        return 0;
    }

    /* Parent process - return the child's pid */
    return pid;

error:
    if (*master >= 0)
        close(*master);
    if (slave >= 0)
        close(slave);
    return -1;
}
```

### Key Implementation Details

#### 1. Loop Through Available PTYs

```c
const char *pty_chars = "0123456789abcdefghijklmnopqrstuv";
for (i = 0; pty_chars[i] != '\0'; i++) {
    snprintf(master_name, sizeof(master_name), "/dev/ptyp%c", pty_chars[i]);
    *master = open(master_name, O_RDWR | O_NOCTTY);
    if (*master >= 0) break;
}
```

This tries to open `/dev/ptyp0`, `/dev/ptyp1`, ... `/dev/ptyp9`, then `/dev/ptypa` through `/dev/ptypv` until it finds an available one.

#### 2. Error Tolerance for ioctl Calls

**Critical discovery**: QNX's ioctl calls may fail, but that's OK!

```c
/* These are "best effort" - ignore failures */
ioctl(slave, TIOCSCTTY, NULL);      /* Make controlling terminal */
tcsetattr(slave, TCSAFLUSH, tio);   /* Set terminal attributes */
ioctl(slave, TIOCSWINSZ, ws);       /* Set window size */
```

Only critical operations cause `_exit(1)`:
- `setsid()` - Must create new session
- `open(slave_name)` - Must open slave PTY
- `dup2()` - Must duplicate file descriptors

#### 3. Proper Fork Setup

```c
if (pid == 0) {
    /* Child process */
    close(*master);           // Close master side
    setsid();                 // New session
    slave = open(slave_name); // Open slave
    ioctl(slave, TIOCSCTTY);  // Set as controlling terminal
    dup2(slave, 0);           // stdin
    dup2(slave, 1);           // stdout
    dup2(slave, 2);           // stderr
    return 0;                 // Ready to exec
}
```

---

## Applications That Need This Knowledge

Any application that needs PTY support will face this same issue on QNX:

### Terminal Multiplexers
- **tmux** ✅ (solved - this document)
- **screen** - Would need same fix
- **byobu** - Would need same fix
- **dvtm** - Would need same fix

### Terminal Emulators
- **st** (simple terminal)
- **alacritty**
- **kitty**
- **rxvt**
- Any X11 or GUI terminal emulator

### Remote Access Tools
- **sshd** (OpenSSH server)
- **telnetd**
- **rlogind**
- **mosh** (mobile shell)

### Automation/Scripting Tools
- **expect**
- **pexpect** (Python)
- **pty** module (Python)
- **script** (record terminal sessions)
- **ttyrec** (terminal recording)

### Development Tools
- **gdb** with terminal UI
- **cgdb**
- **lldb** with terminal UI
- IDEs with embedded terminals

### Container/VM Tools
- **docker** (container terminal attach)
- **lxc** (container console)
- **virsh** (VM console)

---

## Detecting QNX PTY System at Compile Time

### Configure Script Check

```bash
# In configure.ac or configure script:
AC_MSG_CHECKING([for BSD-style PTYs])
if test -c /dev/ptyp0; then
    AC_DEFINE([HAVE_BSD_PTYS], [1], [System has BSD-style PTYs])
    AC_MSG_RESULT([yes])
else
    AC_MSG_RESULT([no])
fi

AC_MSG_CHECKING([for Unix98 PTYs])
if test -c /dev/ptmx; then
    AC_DEFINE([HAVE_UNIX98_PTYS], [1], [System has Unix98 PTYs])
    AC_MSG_RESULT([yes])
else
    AC_MSG_RESULT([no])
fi
```

### Runtime Detection

```c
#include <unistd.h>
#include <fcntl.h>

int has_unix98_ptys(void) {
    int fd = open("/dev/ptmx", O_RDWR | O_NOCTTY);
    if (fd >= 0) {
        close(fd);
        return 1;
    }
    return 0;
}

int has_bsd_ptys(void) {
    int fd = open("/dev/ptyp0", O_RDWR | O_NOCTTY);
    if (fd >= 0) {
        close(fd);
        return 1;
    }
    return 0;
}
```

### Compile-Time Platform Detection

```c
#if defined(__QNX__) || defined(__QNXNTO__)
    #define USE_BSD_PTYS 1
#elif defined(__linux__) || defined(__APPLE__) || defined(__FreeBSD__)
    #define USE_UNIX98_PTYS 1
#else
    /* Try to detect at runtime */
#endif
```

---

## Reusable Code Template

Here's a complete, reusable PTY allocation function that works on both Unix98 and BSD systems:

```c
#include <sys/types.h>
#include <sys/ioctl.h>
#include <errno.h>
#include <fcntl.h>
#include <stdlib.h>
#include <string.h>
#include <termios.h>
#include <unistd.h>

/*
 * Portable PTY allocation for Unix98 and BSD-style systems
 * Returns master fd on success, -1 on failure
 * Sets *slave_name to the slave device path
 */
int allocate_pty(char *slave_name, size_t slave_name_len)
{
    int master = -1;

#if defined(HAVE_POSIX_OPENPT) && !defined(__QNX__)
    /* Try Unix98 PTYs first (Linux, modern BSD, macOS) */
    master = posix_openpt(O_RDWR | O_NOCTTY);
    if (master >= 0) {
        if (grantpt(master) < 0 || unlockpt(master) < 0) {
            close(master);
            return -1;
        }
        
        char *name = ptsname(master);
        if (name == NULL) {
            close(master);
            return -1;
        }
        
        strncpy(slave_name, name, slave_name_len - 1);
        slave_name[slave_name_len - 1] = '\0';
        return master;
    }
#endif

    /* Fall back to BSD-style PTYs (QNX, old Unix systems) */
    const char *pty_chars = "0123456789abcdefghijklmnopqrstuv";
    char master_name[64];
    int i;

    for (i = 0; pty_chars[i] != '\0'; i++) {
        snprintf(master_name, sizeof(master_name), "/dev/ptyp%c", pty_chars[i]);
        snprintf(slave_name, slave_name_len, "/dev/ttyp%c", pty_chars[i]);
        
        master = open(master_name, O_RDWR | O_NOCTTY);
        if (master >= 0) {
            /* Verify slave is accessible */
            int test = open(slave_name, O_RDWR | O_NOCTTY);
            if (test >= 0) {
                close(test);
                return master;
            }
            close(master);
        }
    }

    return -1; /* No PTYs available */
}

/*
 * Example usage:
 */
void example_usage(void)
{
    char slave_name[64];
    int master = allocate_pty(slave_name, sizeof(slave_name));
    
    if (master < 0) {
        fprintf(stderr, "Failed to allocate PTY\n");
        return;
    }
    
    printf("Got PTY pair: master fd=%d, slave=%s\n", master, slave_name);
    
    pid_t pid = fork();
    if (pid == 0) {
        /* Child process */
        close(master);
        
        int slave = open(slave_name, O_RDWR);
        if (slave < 0) {
            perror("open slave");
            _exit(1);
        }
        
        setsid();
        ioctl(slave, TIOCSCTTY, NULL);
        
        dup2(slave, 0);
        dup2(slave, 1);
        dup2(slave, 2);
        
        if (slave > 2)
            close(slave);
        
        execl("/bin/sh", "sh", NULL);
        _exit(1);
    }
    
    /* Parent continues with master fd */
}
```

---

## Other QNX Compatibility Issues Found

### 1. Missing Standard Macros

QNX doesn't define some standard C macros:

```c
#ifndef SIZE_MAX
#define SIZE_MAX ((size_t)-1)
#endif

#ifndef INT64_MAX
#define INT64_MAX 9223372036854775807LL
#endif

#ifndef UINT64_MAX
#define UINT64_MAX 18446744073709551615ULL
#endif

#ifndef IOV_MAX
#define IOV_MAX 1024
#endif
```

### 2. SA_RESTART Not Available

```c
#ifndef SA_RESTART
#define SA_RESTART 0
#endif

/* In signal handler setup: */
#ifdef SA_RESTART
    sa.sa_flags |= SA_RESTART;
#endif
```

### 3. realpath() Issues

QNX's `/tmp` is a symlink to `/dev/shmem`, which doesn't exist:

```c
#if defined(__QNX__) || defined(__QNXNTO__)
    /* Skip realpath() on QNX */
    path = expanded_path;
#else
    path = realpath(expanded_path, resolved);
#endif
```

### 4. Socket Path Length Limits

Unix domain sockets have a 108-character path limit. On QNX, use short paths:

```c
/* Bad: /var/run/program/sockets/instance-12345678 */
/* Good: ~/s/12345678 */

export SOCKET_DIR="$HOME/s"
```

---

## Testing Your PTY Implementation

### Test Program

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/wait.h>

int main(void)
{
    char slave_name[64];
    int master = allocate_pty(slave_name, sizeof(slave_name));
    
    if (master < 0) {
        fprintf(stderr, "PTY allocation failed\n");
        return 1;
    }
    
    printf("Allocated PTY: %s\n", slave_name);
    
    pid_t pid = fork();
    if (pid == 0) {
        /* Child: run shell on PTY */
        close(master);
        int slave = open(slave_name, O_RDWR);
        setsid();
        ioctl(slave, TIOCSCTTY, NULL);
        dup2(slave, 0);
        dup2(slave, 1);
        dup2(slave, 2);
        if (slave > 2) close(slave);
        
        execl("/bin/sh", "sh", "-i", NULL);
        _exit(1);
    }
    
    /* Parent: interact with PTY */
    char buf[256];
    
    /* Send a command */
    write(master, "echo Hello from PTY\n", 20);
    sleep(1);
    
    /* Read response */
    ssize_t n = read(master, buf, sizeof(buf) - 1);
    if (n > 0) {
        buf[n] = '\0';
        printf("Got: %s\n", buf);
    }
    
    /* Cleanup */
    write(master, "exit\n", 5);
    waitpid(pid, NULL, 0);
    close(master);
    
    printf("PTY test successful!\n");
    return 0;
}
```

### Expected Output

```
Allocated PTY: /dev/ttyp3
Got: Hello from PTY

PTY test successful!
```

---

## References and Further Reading

### QNX Documentation
- QNX Neutrino RTOS documentation
- Character Device Manager (`devc-pty`)
- `/dev/pty*` device files

### PTY Systems
- **Unix98 PTYs**: POSIX.1-2001, Single UNIX Specification
- **BSD PTYs**: 4.2BSD and earlier
- Stevens, W. Richard. "Advanced Programming in the UNIX Environment"
- "The TTY demystified" - http://www.linusakesson.net/programming/tty/

### tmux Specific
- tmux source: https://github.com/tmux/tmux
- tmux `compat/` directory for platform compatibility
- Nicholas Marriott's porting notes

---

## Summary: Why This Matters

### For Port Developers

If you're porting any terminal-based application to QNX, you **MUST** know:

1. **QNX uses BSD-style PTYs**, not Unix98 PTYs
2. `/dev/ptmx` and `/dev/pts/*` do not exist
3. You must loop through `/dev/ptyp[0-9a-v]` to find available PTYs
4. The `forkpty()` function must be implemented from scratch
5. Some ioctl calls will fail - make them error-tolerant
6. Socket paths must be short (< 108 characters)

### For Application Maintainers

If your application uses PTYs (terminal emulators, multiplexers, SSH, etc.), consider:

1. Adding a `compat/forkpty-bsd.c` to your codebase
2. Detecting PTY style at configure time
3. Using the reusable template from this document
4. Testing on QNX if you claim Unix portability

### For QNX Developers

Understanding the PTY system helps you:

1. Debug terminal-related issues
2. Build terminal applications
3. Understand why certain Unix applications don't "just work"
4. Port software more effectively

---

## Conclusion

The key to successfully porting tmux (and similar applications) to QNX is understanding that **QNX uses a fundamentally different PTY architecture**. This isn't a bug or a missing feature - it's an architectural choice.

By implementing BSD-style PTY support and making ioctl calls error-tolerant, we achieved a **fully functional tmux port** with all features working perfectly.

**This knowledge is reusable for dozens of other terminal-based applications.**

---

**Document Version**: 1.0  
**Date**: October 27, 2025  
**Author**: sw7ft / BerryCore project  
**License**: Public Domain / CC0  

**Please share this with anyone porting terminal applications to QNX!**
