# Q7 — Linux: Commands, Processes, States, Permissions

> **He asked specifically for:** basic Unix/Linux commands, **processes and their states**,
> **permissions and extended permissions — "everything about it."**
>
> Parts 2 (process states) and 5–6 (permissions) are the ones he named. **Learn those hardest.**

---

# Part 1 — Processes: the fundamentals

**A process is a running instance of a program.** The kernel represents each one with a
`task_struct` in memory, holding its PID, state, memory map, open file descriptors, credentials,
scheduling priority and more.

### Key identifiers

| Term | Meaning |
|------|---------|
| **PID** | Process ID |
| **PPID** | Parent process ID |
| **UID / EUID** | Real / **effective** user ID — *effective* is what permission checks use |
| **GID / EGID** | Real / effective group ID |
| **PGID** | Process group ID (for job control) |
| **SID** | Session ID |
| **TTY** | Controlling terminal |

### How processes are created: fork + exec

```c
pid = fork();          // creates a near-identical COPY of the calling process
if (pid == 0) {
    execve("/bin/ls", args, env);   // REPLACES this process's image with a new program
} else {
    wait(&status);     // parent waits and REAPS the child's exit status
}
```

> ### The fork/exec model — a very likely question
>
> **`fork()` duplicates. `exec()` replaces.** They are separate calls, and that separation is
> deliberate: between the fork and the exec, the child can adjust its environment — redirect stdout,
> close file descriptors, drop privileges — before running the new program. **That is exactly how a
> shell implements `ls > file.txt`.**
>
> **Copy-on-write** makes `fork()` cheap: the child doesn't get a real copy of the parent's memory.
> Both share the same physical pages, marked read-only. Only when one *writes* does the kernel copy
> that page. So forking a 4 GB process costs almost nothing if it immediately execs.

**PID 1** is `init` (today: **systemd**). It is the ancestor of all processes and has a special job:
**adopting orphans** (see below). **PID 1 cannot be killed**, and if it dies the kernel panics.

---

# Part 2 — ⭐ Process states (he asked for this by name)

```bash
ps aux            # the STAT column
ps -eo pid,ppid,stat,comm
top               # the S column
cat /proc/<pid>/status | grep State
```

## The states

| Code | Name | Meaning |
|------|------|---------|
| **R** | **Running / Runnable** | Executing on a CPU, **or** sitting in the run queue ready to. `ps` does not distinguish these |
| **S** | **Interruptible sleep** | Waiting for an event (I/O, a timer, a signal). **Can be woken by a signal.** The vast majority of processes on any system are here |
| **D** | **Uninterruptible sleep** | Blocked in the kernel, usually on I/O. ⚠️ **Cannot be interrupted — not even by SIGKILL** |
| **T** | **Stopped** | Suspended by SIGSTOP/SIGTSTP (Ctrl+Z), or by a debugger |
| **t** | **Tracing stop** | Stopped by a debugger (ptrace) |
| **Z** | **Zombie / defunct** | Finished, but the parent hasn't reaped its exit status |
| **X** | **Dead** | Being torn down. You should never observe this |
| **I** | **Idle kernel thread** | Added in Linux 4.14 — stops idle kernel threads inflating load average |

### The modifier flags (appended, e.g. `Ss`, `D+`, `R<`)

| Flag | Meaning |
|------|---------|
| `<` | High priority (negative nice) |
| `N` | Low priority (positive nice) |
| `L` | Has pages locked in memory |
| `s` | **Session leader** |
| `l` | Multi-threaded |
| `+` | **In the foreground process group** |

So `Ss` = sleeping session leader. `R+` = running in the foreground. `D<` = uninterruptible,
high priority.

---

## ⭐ D state — uninterruptible sleep

**The state most likely to be probed, because it explains "why can't I kill this process?"**

```
Process calls read() on a file
  → kernel issues a request to the disk driver
  → process is put in D state while the hardware works
  → data arrives, interrupt fires, process moves back to R
```

> ### Why `kill -9` does not work on a D-state process
>
> **A process in D state is executing inside the kernel, holding kernel resources — locks, buffers,
> partially-completed I/O structures.** Signals are only delivered when a process is about to return
> to userspace. A D-state process never reaches that check.
>
> Interrupting it mid-operation could corrupt kernel data structures, so the kernel **refuses to**.
>
> **The process exits D state when the I/O completes — or never, if the underlying device is gone.**

**When D state becomes a problem:**
- **A hung NFS mount** — the classic case. Processes pile up in D forever, unkillable. Only fixing
  the network or a lazy unmount (`umount -l`) releases them
- A failing disk retrying reads
- Overloaded storage — many processes in D
- iSCSI/SAN path loss

**Why it matters for monitoring:** ⭐ **Linux counts D-state processes in the load average.** So a
storage problem produces a load average of 50 on a machine with idle CPUs. **A high load average
with low CPU utilisation means I/O wait, not CPU pressure.** That's a genuinely useful production
insight and a great thing to say.

```bash
ps -eo pid,stat,wchan:30,comm | awk '$2 ~ /D/'   # wchan shows the kernel function it is blocked in
cat /proc/<pid>/stack                             # kernel stack trace (needs root)
vmstat 1                                          # the 'b' column = processes blocked on I/O
iostat -x 1                                       # %util, await — confirms a disk problem
```

---

## ⭐ Zombie processes (Z)

```
Child finishes → kernel keeps a minimal entry holding the EXIT STATUS
              → waits for the parent to call wait()
              → parent reaps it → entry removed
              → if the parent NEVER calls wait() → the entry stays = ZOMBIE
```

> **A zombie is not running. It uses no CPU and no memory** — only a slot in the process table.
> It exists solely to hold the exit status until the parent asks for it.
>
> **You cannot kill a zombie — it is already dead.** `kill -9 <zombie_pid>` does nothing.

**How to actually clear one:**
- Signal the **parent** (`kill -CHLD <ppid>`) to prompt it to reap
- **Kill or restart the parent.** The zombie is then re-parented to PID 1, which reaps it
  immediately

**Why they matter:** a few zombies are harmless. A **leaking** parent that never reaps will exhaust
the process table (`kernel.pid_max`), and then **nothing on the system can fork** — no new SSH
sessions, no new processes. That's the real failure mode.

```bash
ps aux | awk '$8 ~ /^Z/ { print $2, $11 }'
ps -eo pid,ppid,stat,comm | grep -w Z          # find the PARENT — that's the bug
```

### ⭐ Zombie vs Orphan — a guaranteed follow-up

| | **Zombie** | **Orphan** |
|---|-----------|-----------|
| **Who died?** | The **child** | The **parent** |
| **State** | Terminated, unreaped | **Still running** |
| **Problem?** | Yes — leaks table entries | No — handled automatically |
| **Resolution** | Parent must `wait()`, or be killed | **Re-parented to PID 1**, which reaps it on exit |

**One sentence:** *"A zombie is a dead child whose parent hasn't collected it. An orphan is a live
child whose parent died — and init adopts it, so orphans are self-correcting while zombies are not."*

> ### The container connection — a strong bonus point
>
> In a container, **your application is PID 1**. But most applications aren't written to be init:
> they don't reap adopted orphans, and **they don't get default signal handlers** — so a naive PID 1
> ignores SIGTERM and takes the full 30-second grace period before SIGKILL on every deployment.
>
> **The fix:** `tini`, `dumb-init`, or `shareProcessNamespace`/`docker run --init`. Kubernetes'
> `pause` container plays this role for the pod sandbox.
>
> **This links straight back to Q1** and to your own work on graceful shutdown.

---

# Part 3 — Signals

**Software interrupts delivered to a process.**

| # | Signal | Default action | Catchable? | Notes |
|---|--------|---------------|-----------|-------|
| 1 | **SIGHUP** | Terminate | ✅ | Terminal closed. **Conventionally repurposed to mean "reload config"** — nginx, sshd |
| 2 | **SIGINT** | Terminate | ✅ | **Ctrl+C** |
| 3 | SIGQUIT | Core dump | ✅ | Ctrl+\ . **In Java, dumps all thread stacks** — very useful |
| 9 | **SIGKILL** | Terminate | ❌ **Never** | Handled entirely by the kernel. No cleanup |
| 11 | SIGSEGV | Core dump | ✅ | Invalid memory access |
| 13 | SIGPIPE | Terminate | ✅ | Wrote to a closed pipe — why `cmd \| head` ends cleanly |
| 15 | **SIGTERM** | Terminate | ✅ | **The default of `kill`.** The polite request |
| 17 | SIGCHLD | Ignore | ✅ | A child changed state — the reaping trigger |
| 18 | SIGCONT | Continue | ✅ | Resume a stopped process |
| 19 | **SIGSTOP** | Stop | ❌ **Never** | Kernel-enforced suspend |
| 20 | SIGTSTP | Stop | ✅ | **Ctrl+Z** |

### ⭐ SIGTERM vs SIGKILL — the key answer

> **SIGTERM (15)** is a **request**. The process receives it, can run a handler, flush buffers, close
> connections, deregister from a load balancer, and exit cleanly. **This is what `kill` sends by
> default, and what Kubernetes sends first.**
>
> **SIGKILL (9)** is **not delivered to the process at all** — the kernel destroys it. No handler
> runs, no cleanup, no flush. Open files close uncleanly; in-flight work is lost.
>
> **`kill -9` should be the last resort, not the first instinct.** Reaching for it habitually is a
> tell that someone doesn't know what SIGTERM does.
>
> **The only two uncatchable signals: SIGKILL (9) and SIGSTOP (19).**

**Kubernetes ties this together:** on pod deletion the kubelet sends **SIGTERM**, waits
`terminationGracePeriodSeconds` (default 30), then sends **SIGKILL**. Meanwhile the pod's removal
from the EndpointSlice happens **in parallel**, not before — which is the race that causes 502s
during deploys, and why a `preStop` sleep is the standard fix.

```bash
kill -l                  # list all signals
kill -TERM <pid>         # or kill <pid> — same thing
kill -9 <pid>
pkill -f "pattern"       # by command line
killall nginx
trap 'echo caught; exit' SIGTERM SIGINT     # catch in a shell script
```

---

# Part 4 — Job control and scheduling

```bash
command &            # run in the background
Ctrl+Z               # suspend → T state
jobs                 # list jobs
fg %1                # bring to foreground
bg %1                # resume in background
nohup command &      # immune to SIGHUP — survives logout
disown -h %1         # detach an ALREADY-running job from the shell
setsid command       # new session, fully detached
```

> **Why `nohup` exists:** when a terminal closes, the kernel sends **SIGHUP** to the foreground
> process group of that session. `nohup` makes the process ignore it. For anything long-running the
> better modern answer is **`systemd-run --user`, tmux, or screen** — and in production, a proper
> systemd unit.

### Priority

```bash
nice -n 10 command        # start with lower priority (higher nice = nicer = less CPU)
renice -n 5 -p 1234       # change a running process
```

**Nice range: −20 (highest priority) to +19 (lowest).** Only root can set a *negative* nice value.

Linux uses **CFS (Completely Fair Scheduler)** for normal tasks — it tracks virtual runtime and
always runs the task that has had the least CPU time, weighted by nice value.
*(Newer kernels, 6.6+, use EEVDF as the successor.)*

---

# Part 5 — ⭐ Permissions (he asked for this)

```bash
$ ls -l
-rwxr-xr--  1 mahima devops  4096 Sep  9 10:00 script.sh
│└┬┘└┬┘└┬┘   │   │      │
│ │  │  │    │   │      └── group
│ │  │  │    │   └───────── owner
│ │  │  │    └───────────── hard link count
│ │  │  └── others:  r--  (4)
│ │  └───── group:   r-x  (5)
│ └──────── owner:   rwx  (7)
└────────── file type
```

### File types (first character)

| Char | Type |
|------|------|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device (`/dev/null`, `/dev/tty`) |
| `b` | Block device (`/dev/sda`) |
| `p` | Named pipe (FIFO) |
| `s` | Socket |

### The three permissions

| Perm | Value | On a FILE | On a DIRECTORY |
|------|-------|-----------|----------------|
| **r** | 4 | Read contents | **List** the names inside |
| **w** | 2 | Modify contents | **Create/delete/rename** entries |
| **x** | 1 | Execute it | **Enter/traverse** it (`cd`, access a path through it) |

> ### ⭐ Directory permissions are the classic trick question
>
> **On a directory, the meanings are completely different from a file:**
>
> - **`x` without `r`** → you can `cd` into it and access files **if you already know their exact
>   names**, but `ls` fails. (Used for `/home/user` style privacy.)
> - **`r` without `x`** → `ls` shows the names, but you cannot access anything inside or `cd` in.
>   Almost useless.
> - ⭐ **`w` on a directory lets you DELETE a file inside it — even a file you don't own and have no
>   write permission on.** Deleting is modifying the *directory*, not the file. **This is exactly why
>   the sticky bit exists.**
>
> That last point is a superb thing to volunteer.

### Octal notation

```
rwx = 4+2+1 = 7      r-x = 4+0+1 = 5
rw- = 4+2+0 = 6      r-- = 4+0+0 = 4
```

| Mode | Meaning | Typical use |
|------|---------|-------------|
| **644** | `rw-r--r--` | Regular files |
| **755** | `rwxr-xr-x` | Executables, directories |
| **600** | `rw-------` | **Private — SSH private keys, secrets** |
| **700** | `rwx------` | Private directories (`~/.ssh`) |
| **777** | `rwxrwxrwx` | ⚠️ **Never in production.** The universal "I gave up" signal |

```bash
chmod 755 file
chmod u+x file            # symbolic: add execute for the user
chmod go-w file           # remove write for group and others
chmod -R 755 dir/         # recursive
chmod a+X dir/            # capital X = execute ONLY on dirs & already-executable files ⭐
chown user:group file
chgrp devops file
```

**`chmod -R a+X` is a genuinely useful trick** — recursively add execute to directories without
making every text file executable.

### umask

**A mask of permissions to REMOVE from defaults.**

```
Default for files:       666  (rw-rw-rw-)   ← never x, for safety
Default for directories: 777  (rwxrwxrwx)

umask 022  →  files: 666 - 022 = 644
              dirs:  777 - 022 = 755

umask 077  →  files: 600, dirs: 700   (private — good for a secure server)
```

> **Precisely:** umask is a bitwise **AND with the complement** (`mode & ~umask`), not arithmetic
> subtraction. It happens to look like subtraction for common values. **Saying "it's a mask, not a
> subtraction" is a nice depth signal.**

---

# Part 6 — ⭐ Extended / special permissions (he asked for this by name)

Three additional bits beyond rwx, forming a **fourth octal digit**.

| Bit | Octal | Effect |
|-----|-------|--------|
| **setuid** | **4** | Executable runs with the **owner's** privileges, not the caller's |
| **setgid** | **2** | On a file: runs with the **group's** privileges. **On a directory: new files inherit the directory's group** |
| **sticky** | **1** | On a directory: **only the file's owner (or root) can delete or rename** its contents |

## setuid (SUID)

```bash
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 /usr/bin/passwd
   ↑
   's' where the owner's 'x' would be
```

> ### Why `passwd` needs setuid — the canonical example
>
> Changing your password means writing to **`/etc/shadow`**, which is `-rw------- root root`.
> A normal user has **no** access to it at all.
>
> Because `/usr/bin/passwd` is setuid-root, **when you run it, the process's effective UID becomes
> root** — so it can write the file. The program itself enforces that you may only change *your own*
> entry.
>
> **This is why the real UID and effective UID are separate concepts:** the real UID stays *you*
> (so the program knows whose password to change), while the effective UID is *root* (so it has the
> access).

⚠️ **setuid is a major attack surface.** A buffer overflow in a setuid-root binary gives an attacker
root. Auditing for unexpected setuid binaries is standard hardening:

```bash
find / -perm -4000 -type f 2>/dev/null      # all setuid files
find / -perm -2000 -type f 2>/dev/null      # all setgid files
find / -perm -6000 -type f 2>/dev/null      # both
```

**setuid is ignored on shell scripts** on Linux — because of an unfixable race between the kernel
opening the interpreter and the script being swapped. Only compiled binaries honour it.

## setgid (SGID)

**On a directory it is genuinely useful and non-obvious:**

```bash
mkdir /shared
chgrp devops /shared
chmod 2775 /shared          # the leading 2 = setgid
```

Now **every file created in `/shared` inherits the group `devops`**, regardless of the creator's
primary group. Without it, files get the creator's own primary group and other team members can't
write to them.

**This is the standard answer for "how do you set up a shared team directory?"**

## Sticky bit

```bash
$ ls -ld /tmp
drwxrwxrwt 15 root root 4096 /tmp
         ↑
         't' instead of 'x' on others
```

> `/tmp` is `777` — everyone can write. Without the sticky bit, **anyone could delete anyone else's
> files**, because (as noted in Part 5) write permission on a *directory* permits deleting entries
> regardless of who owns them.
>
> **The sticky bit restricts deletion to the file's owner, the directory's owner, or root.**
> That's what makes a world-writable `/tmp` safe.

## Reading the letters

| You see | Meaning |
|---------|---------|
| **`s`** in owner's x position | setuid **and** execute is set |
| **`S`** (capital) | setuid set but **execute is NOT** — usually a mistake |
| **`s`** in group's x position | setgid + execute |
| **`S`** (capital) in group | setgid without execute |
| **`t`** in others' x position | sticky + execute |
| **`T`** (capital) | sticky without execute |

> **Capital letter = the corresponding execute bit is missing.** Knowing this is a genuine depth
> signal — most people have never noticed the case distinction.

```bash
chmod 4755 file      # setuid  → rwsr-xr-x
chmod 2775 dir       # setgid  → rwxrwsr-x
chmod 1777 dir       # sticky  → rwxrwxrwt
chmod u+s / g+s / +t file
```

---

# Part 7 — ACLs (finer-grained permissions)

Standard permissions only express **owner / group / others**. ACLs let you grant access to
**specific additional users or groups**.

```bash
getfacl file
setfacl -m u:ravi:rw file           # give user ravi read+write
setfacl -m g:auditors:r file        # give a group read
setfacl -x u:ravi file              # remove that entry
setfacl -b file                     # remove ALL ACLs
setfacl -d -m u:ravi:rw dir/        # DEFAULT acl — inherited by new files in dir
```

> **The `+` in `ls -l`** is how you spot them:
> ```
> -rw-rwxr--+ 1 mahima devops 0 Sep 9 10:00 file
>           ↑ this plus sign means an ACL is present
> ```
> **If permissions look right but access is still denied, check for an ACL.** Very good
> troubleshooting instinct to mention.

⚠️ **The mask entry:** with ACLs present, the `group` bits in `ls -l` actually display the ACL
**mask** — the maximum permission any named user or group entry can have. This confuses people
constantly. `getfacl` shows the truth.

---

# Part 8 — File attributes (chattr)

A separate mechanism from permissions, enforced at the **filesystem** level.

```bash
lsattr file
chattr +i file      # IMMUTABLE — cannot be modified, deleted, renamed, or linked
chattr -i file      # remove
chattr +a file      # APPEND-ONLY — can only be added to (great for logs)
```

> ### ⭐ The killer demo
> **A file with `+i` cannot be deleted even by root.**
> ```bash
> sudo chattr +i /etc/resolv.conf
> sudo rm /etc/resolv.conf     # Operation not permitted — as ROOT
> ```
> Root must first remove the attribute (`chattr -i`). This is genuinely surprising and makes the
> point that **permissions are not the only access control layer**. It's also a real hardening
> technique — and a known persistence trick used by attackers, so worth knowing defensively.

**`+a` (append-only)** is used for tamper-resistant audit logs: entries can be added but not
rewritten or truncated.

---

# Part 9 — Capabilities (the modern replacement for setuid)

**The problem with setuid: it's all-or-nothing.** A program that only needs to bind port 80 gets
*full root*.

**Capabilities split root's power into ~40 discrete privileges.**

| Capability | Grants |
|-----------|--------|
| `CAP_NET_BIND_SERVICE` | Bind to ports below 1024 |
| `CAP_NET_ADMIN` | Configure networking |
| `CAP_NET_RAW` | Raw sockets — **why `ping` needs it** |
| `CAP_SYS_ADMIN` | A huge grab-bag — effectively root. Avoid |
| `CAP_CHOWN` | Change file ownership |
| `CAP_SYS_TIME` | Set the system clock |

```bash
getcap /usr/bin/ping
setcap cap_net_bind_service=+ep /usr/local/bin/myserver   # bind :80 without root
capsh --print
```

> **The container link:** this is exactly what Kubernetes `securityContext.capabilities` controls.
> **Best practice — `drop: ["ALL"]`, then add back only what's needed** — plus
> `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`.
>
> **In a banking interview, mention this.** Container hardening will absolutely come up.

---

# Part 10 — Users, groups and sudo

```bash
/etc/passwd    username:x:UID:GID:comment:home:shell     ← world-readable, no passwords
/etc/shadow    username:$6$salt$hash:lastchg:...          ← root only, hashed passwords
/etc/group     groupname:x:GID:member1,member2
/etc/sudoers   who may run what as whom  (edit with visudo ONLY)
```

**The `x` in `/etc/passwd` is a placeholder** — passwords moved to `/etc/shadow` in the 1980s
precisely because `/etc/passwd` must be world-readable (every `ls -l` needs it to map UIDs to names),
and world-readable password hashes are an offline-cracking gift.

**`$6$` = SHA-512 crypt.** `$y$` = yescrypt (modern default on Debian/Ubuntu). `$1$` = MD5 — ancient.

```bash
id                     # your UIDs and groups
whoami / who / w       # current users
useradd -m -s /bin/bash user
usermod -aG docker user   # ⚠️ -a is essential — without it you REPLACE all groups
passwd user
su - user              # switch user, full login environment
sudo -u user command
sudo -l                # what am I allowed to run?
```

> ⚠️ **`usermod -G` without `-a` silently removes the user from every group not listed.** A classic
> way to lock someone out of `sudo`. Always `-aG`.
>
> **Group changes require a new login to take effect** — your shell's group list was set at login.

---

# Part 11 — Files, inodes and links

**An inode holds a file's metadata** — permissions, owner, timestamps, size, and pointers to the
data blocks. **It does not hold the filename.** The name lives in the *directory entry*, which maps
name → inode number.

| | **Hard link** | **Symbolic (soft) link** |
|---|--------------|--------------------------|
| **Points to** | The **inode** | A **path string** |
| **Same inode?** | Yes | No |
| **Across filesystems?** | ❌ No | ✅ Yes |
| **To a directory?** | ❌ No | ✅ Yes |
| **Original deleted?** | Data survives | **Broken (dangling) link** |

```bash
ln file hardlink
ln -s file symlink
ls -li              # show inode numbers — hard links share one
stat file
```

> ### ⭐ This explains the classic `df` vs `du` puzzle
>
> **A file's data is freed only when its link count reaches zero AND no process holds it open.**
>
> So if you `rm` a 50 GB log file while a process still has it open, **the directory entry is gone —
> `du` and `ls` no longer see it — but the disk space is NOT released**, because the file descriptor
> is still an open reference. `df` still shows the disk full.
>
> **This is exactly the "df says there's space but writes fail" scenario.** Diagnose with
> `lsof +L1` (files with link count 0), and fix without a restart via
> `truncate -s 0 /proc/<pid>/fd/<n>`.
>
> **The other cause of the same symptom: inode exhaustion.** `df -h` shows free space but `df -i`
> shows 100% inodes used — millions of tiny files. Same `ENOSPC` error, completely different fix.
>
> **You already know this material. It's one of your strongest ready-made answers.**

---

# Part 12 — Memory

| Term | Meaning |
|------|---------|
| **Virtual memory** | Each process gets its own address space; the MMU maps it to physical pages |
| **VSZ** | Total **virtual** size — includes unused reservations and shared libraries. **Usually misleading** |
| **RSS** | **Resident Set Size** — physical RAM actually in use. Double-counts shared pages |
| **PSS** | Proportional Set Size — shared pages divided among users. The fairest metric |
| **Page cache** | Cached file data in RAM. **Counted as "used" but is reclaimable** |
| **Swap** | Disk used as overflow |
| **OOM killer** | Kernel kills a process when memory is exhausted |

```bash
free -h                       # look at "available", NOT "free"
cat /proc/meminfo
ps aux --sort=-%mem | head
smem -tk                      # PSS
dmesg -T | grep -i "killed process"      # OOM kill evidence
```

> ⭐ **"Linux is using all my RAM!"** — that's normal and desirable. **Free RAM is wasted RAM**;
> the kernel fills it with page cache and reclaims it instantly when applications need it.
> **Read the `available` column, not `free`.**

**The OOM killer** scores processes by memory usage and `oom_score_adj`, then kills the highest. In
Kubernetes, a container exceeding its **memory limit** is OOM-killed by its **cgroup**, producing
`OOMKilled` with **exit code 137** (128 + 9 = SIGKILL). **Memory limits are enforced by kill, not by
throttling** — unlike CPU limits, which throttle. That contrast is a great detail.

---

# Part 13 — Namespaces and cgroups (your differentiator)

> **These two kernel features ARE containers. Saying so confidently is a strong move for a platform
> engineering role — it shows you know Docker is a convenience wrapper, not magic.**

### Namespaces — what a process can SEE (isolation)

| Namespace | Isolates |
|-----------|----------|
| **PID** | Process IDs — your app sees itself as PID 1 |
| **NET** | Interfaces, routes, iptables, ports |
| **MNT** | Mount points / filesystem view |
| **UTS** | Hostname and domain name |
| **IPC** | Shared memory, semaphores |
| **USER** | UID/GID mapping — root in the container, unprivileged outside |
| **CGROUP** | The cgroup root |
| **TIME** | System clock offset (Linux 5.6+) |

### cgroups — what a process can USE (resource limits)

Limit and account for CPU, memory, block I/O, PIDs and network per group of processes.

```bash
lsns                              # list namespaces
ls -l /proc/<pid>/ns/             # a process's namespaces
cat /sys/fs/cgroup/...            # cgroup v2 hierarchy
systemd-cgls                      # cgroup tree
nsenter -t <pid> -n ip addr       # ⭐ enter a container's NETWORK namespace from the host
unshare --fork --pid --mount-proc bash    # make your own PID namespace
```

> **`nsenter` is a genuinely useful production skill** — it lets you run `tcpdump` or `ip` inside a
> container's network namespace **from the host**, even when the container image has no debugging
> tools installed. That's how you debug a distroless container.
>
> **In Kubernetes, all containers in a pod share the NET, IPC and UTS namespaces** (held open by the
> `pause` container) — which is exactly why they reach each other over `localhost` and why a sidecar
> can see the same network interfaces. **That ties back to Q1's pod-creation flow.**

---

# Part 14 — systemd

```bash
systemctl status nginx
systemctl start / stop / restart / reload nginx
systemctl enable --now nginx         # start now AND at boot
systemctl daemon-reload              # after editing a unit file
systemctl list-units --failed        # ⭐ first command on a misbehaving box
journalctl -u nginx -f               # follow logs for one unit
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b                 # errors since this boot
systemd-analyze blame                # what slowed the boot
```

**`restart` vs `reload`:** restart stops and starts (brief downtime); reload signals the process to
re-read config **without dropping connections** — usually SIGHUP. Prefer reload where supported.

**Unit types:** `.service`, `.socket`, `.timer` (a cron replacement with better logging and
dependency handling), `.target`, `.mount`.

---

# Part 15 — Command reference

### Files and navigation
```bash
ls -lah / -lt / -lS       # long+hidden+human / by time / by size
find /path -name "*.log" -mtime +7 -delete
find . -type f -size +100M
du -sh * | sort -rh | head -10        # ⭐ biggest items here
df -h ; df -i                          # ⭐ space AND inodes
tree -L 2
stat file
```

### Text processing
```bash
grep -r "pattern" . ; grep -v ; grep -i ; grep -c ; grep -A3 -B3
awk '{print $1, $3}' ; awk -F: '$3 > 1000 {print $1}'
sed 's/old/new/g' file ; sed -i.bak 's/a/b/g' file
cut -d: -f1 /etc/passwd
sort | uniq -c | sort -rn              # ⭐ the frequency-count idiom
tr -d '\r' ; wc -l ; head -20 ; tail -f
jq '.items[].metadata.name' file.json
```

### Processes and performance
```bash
ps aux --sort=-%cpu | head
top / htop
pidof nginx ; pgrep -f pattern
lsof -p <pid> ; lsof -i :443 ; lsof +L1
strace -p <pid> ; strace -e trace=openat -f cmd
vmstat 1 ; iostat -x 1 ; mpstat -P ALL 1 ; sar
uptime                                  # load average: 1, 5, 15 min
```

### Networking
```bash
ip a ; ip r ; ip neigh
ss -tulpn                               # ⭐ replaces netstat
ping / traceroute / mtr
dig / nslookup / host
curl -v / -I / -w
tcpdump -i any -n port 443
nc -zv host 443                         # port reachability test
iptables -L -n -v ; nft list ruleset
```

### Archives and transfer
```bash
tar -czf a.tar.gz dir/ ; tar -xzf a.tar.gz
rsync -avz --progress src/ user@host:/dst/
scp file user@host:/path
```

### Disk
```bash
lsblk ; blkid ; mount | column -t
mount /dev/sdb1 /mnt ; umount -l /mnt   # -l = lazy, for busy/hung mounts
fdisk -l ; parted -l
```

---

# Interview follow-ups with answers

**Q. What are the Linux process states?**
R (running/runnable), S (interruptible sleep), D (uninterruptible sleep), T (stopped), Z (zombie),
X (dead), I (idle kernel thread). Plus modifiers like `s` (session leader) and `+` (foreground).

**Q. Why can't you kill a process in D state?**
It's blocked inside the kernel holding kernel resources. Signals are only delivered when returning
to userspace, and a D-state process never reaches that point. It exits D when the I/O completes —
which is why a hung NFS mount produces permanently unkillable processes.

**Q. What is a zombie and how do you kill one?**
A terminated child whose parent hasn't reaped its exit status. You cannot kill it — it's already
dead. Signal or kill the **parent**; the zombie is then re-parented to init and reaped.

**Q. Zombie vs orphan?**
Zombie = dead child, parent hasn't collected it → leaks process table entries.
Orphan = live child whose parent died → adopted by PID 1, self-correcting.

**Q. SIGTERM vs SIGKILL?**
SIGTERM is a catchable request allowing cleanup. SIGKILL is uncatchable and handled by the kernel —
no handler runs. Only SIGKILL (9) and SIGSTOP (19) cannot be caught.

**Q. What does chmod 755 mean?**
Owner rwx (7), group r-x (5), others r-x (5). Standard for executables and directories.

**Q. What is setuid and give an example.**
The binary runs with the file owner's privileges. `/usr/bin/passwd` is setuid-root so a normal user
can update `/etc/shadow`, which is root-only. It's why real and effective UID are separate.

**Q. What does the sticky bit do?**
On a directory, restricts deletion to the file's owner, the directory's owner, or root. `/tmp` is
`1777`. Without it, anyone with write permission on the directory could delete anyone's files.

**Q. Can you delete a file you don't own?**
**Yes** — if you have write permission on the *directory*. Deleting removes a directory entry, which
is modifying the directory, not the file. The sticky bit exists precisely to prevent this.

**Q. What is umask?**
A mask of bits removed from default permissions (666 for files, 777 for dirs). `umask 022` → 644
and 755. Technically `mode & ~umask`, not subtraction.

**Q. How do containers isolate processes?**
**Namespaces** control what a process can *see* (PID, NET, MNT, UTS, IPC, USER, CGROUP, TIME).
**cgroups** control what it can *use* (CPU, memory, I/O, PIDs). Containers are these two kernel
features plus a packaging format — not a VM.

**Q. `df` shows free space but writes fail. Why?**
Either **inode exhaustion** (`df -i` at 100%) or **deleted-but-open files** — a process holds an fd
on an unlinked large file, so the space isn't released. Find with `lsof +L1`; fix with
`truncate -s 0 /proc/<pid>/fd/<n>` or restart the holder.

**Q. Load average is 40 but CPU is idle. What's happening?**
Linux includes **D-state (uninterruptible) processes** in load average. High load with idle CPU means
processes blocked on I/O — check `vmstat` (the `b` column) and `iostat -x`.

---

## Hands-on for this question
See **`LABS.md` → Lab 8 (Processes and signals)** and **Lab 9 (Permissions)**. You will *create* a
zombie, *create* an orphan, watch `kill -9` fail on a D-state process, and prove that a `+i` file
resists root. Twenty minutes of that beats hours of reading.

**Sources for process state details:**
[LinuxBlog.io — Linux process states](https://linuxblog.io/linux-process-states-explained/) ·
[damonsec.com — Process states guide](https://www.damonsec.com/blog/linux-process-states-guide)
