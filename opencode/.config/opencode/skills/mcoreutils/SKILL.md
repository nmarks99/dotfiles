---
name: mcoreutils
description: Integrate and operate EPICS MCoreUtils in Linux IOCs using mcoreutils.dbd, thread rtrules, CPU affinity, real-time scheduling, thread diagnostics, and memory locking. Use when configuring MCoreUtils builds, IOC Makefiles, st.cmd, /etc/rtrules, .rtrules, mcoreThread* commands, or mcoreMLock.
compatibility: Linux with EPICS Base 3.15.1 or newer
metadata:
  module: MCoreUtils
  analyzed-version: 1.2.4-SNAPSHOT
---

# MCoreUtils

Use MCoreUtils to inspect and tune real-time properties of EPICS IOC threads on Linux. It can:

- Show each EPICS thread's LWP ID, EPICS OSI priority, POSIX priority, scheduling policy, and CPU affinity.
- Apply scheduling policy, EPICS priority, and CPU affinity rules when EPICS threads start.
- Lock all current and future IOC process memory into RAM.

MCoreUtils is a Linux-only support library. It provides `mcoreutils`, `mcoreutils.dbd`, and IOC shell commands. It does not provide records, device support, database templates, or a standalone IOC.

## IOC Integration

Build MCoreUtils against the same EPICS Base used by the IOC. In the IOC's `configure/RELEASE` or `configure/RELEASE.local`, add:

```makefile
MCOREUTILS = /path/to/MCoreUtils
EPICS_BASE = /path/to/epics-base
```

Keep `EPICS_BASE` after support module definitions.

MCoreUtils only declares `LIBRARY_IOC_Linux`, so restrict a consuming IOC product to Linux. In the IOC source Makefile:

```makefile
PROD_IOC_Linux += myioc

DBD += myioc.dbd
myioc_DBD += base.dbd
myioc_DBD += mcoreutils.dbd

myioc_SRCS += myioc_registerRecordDeviceDriver.cpp
myioc_SRCS_DEFAULT += myiocMain.cpp

myioc_LIBS += mcoreutils
myioc_LIBS += $(EPICS_BASE_IOC_LIBS)
```

Library order matters: `mcoreutils` must precede the EPICS Base libraries.

The `mcoreutils.dbd` fragment contains `registrar(mcoreRegister)`. Calling the generated registration function initializes MCoreUtils and exposes its IOC shell commands:

```iocsh
< envPaths
cd "${TOP}"

dbLoadDatabase "dbd/myioc.dbd"
myioc_registerRecordDeviceDriver pdbbase

# Add runtime rules here if needed, before target threads are created.

dbLoadRecords "db/myioc.db"
cd "${TOP}/iocBoot/${IOC}"
iocInit
```

Do not call MCoreUtils commands before `myioc_registerRecordDeviceDriver pdbbase`.

## Initialization Timing

During record/device-driver registration, MCoreUtils:

1. Initializes extended thread display support.
2. Reads `/etc/rtrules`.
3. Reads the user rule file.
4. Installs an EPICS thread-start hook.
5. Registers the IOC shell commands.

The user rule file defaults to `$HOME/.rtrules`. `EPICS_MCORE_USERCONFIG` changes the filename relative to `$HOME`; it is not an independent absolute path.

Set `HOME` and `EPICS_MCORE_USERCONFIG` before the generated `_registerRecordDeviceDriver` call. Files are read once and are not automatically reloaded.

Rules loaded during registration apply to subsequently created EPICS threads. Rules added through IOC shell should be added immediately after registration and before the driver configuration or `iocInit` operation that creates the target threads.

Rules do not retroactively modify existing threads. Deleting a rule does not revert changes already applied to threads.

## Thread Rule Format

Both rule files use:

```text
name:policy:priority:affinity:pattern
```

Example:

```text
# Put CA receiver threads on CPUs 0 and 2 using round-robin scheduling.
CAS-recv:RR:*:0,2:^CAS-cl.*

# Increase scan task priorities and confine them to CPUs 1 through 3.
scan:*:+5:1-3:^scan-.*
```

Fields:

| Field | Meaning |
|---|---|
| `name` | Unique rule identifier. A later rule with the same name replaces the earlier rule. |
| `policy` | `OTHER`, `FIFO`, `RR`, `BATCH`, or `IDLE`; the first letter is sufficient and case-insensitive. Use `*` for no change. |
| `priority` | EPICS OSI priority, not raw Linux scheduler priority. Use an absolute integer or `+N`. Use `*` for no change. |
| `affinity` | CPU numbers and inclusive ranges, such as `0`, `0,2`, or `1-3`. Use `*` for no change. |
| `pattern` | POSIX extended regular expression matched against the EPICS thread name. |

Patterns are unanchored and case-sensitive. Prefer `^...$` when matching a complete thread name. Every matching rule is applied in list order, not only the first match. Later matching rules can override earlier policy, priority, or affinity values.

A user rule with the same name as a system rule replaces it and is appended to the end of the rule list. This may alter ordering when rules overlap.

Keep lines under 256 bytes. Do not include whitespace around fields. A malformed non-comment line stops parsing the remainder of that file.

## IOC Shell Commands

### Inspect Threads

```iocsh
mcoreThreadShowAll 0
mcoreThreadShow "threadName" 0
```

Output columns are:

```text
NAME EPICS ID LWP ID OSIPRI OSSPRI STATE POLICY CPUSET
```

- `OSIPRI` is the EPICS OS-independent priority.
- `OSSPRI` is the live POSIX scheduler priority.
- `CPUSET` is the live Linux affinity mask.
- `level` is required by the IOC shell definition but currently has no effect.
- Thread names are truncated to 16 characters in output.

`mcoreThreadShow` accepts a thread name, EPICS thread ID, or LWP ID for display only. Prefer names.

### Manage Rules

```iocsh
mcoreThreadRulesShow
mcoreThreadRuleAdd "ruleName" "RR" "50" "0-1" "^targetThread$"
mcoreThreadRuleDelete "ruleName"
```

`mcoreThreadRuleAdd` adds or replaces a rule, but it only affects future thread starts. It does not apply the new rule to existing threads.

All five arguments are required. Use quoted `"*"` for unchanged properties:

```iocsh
mcoreThreadRuleAdd "pinCallbacks" "*" "*" "2-3" "^cb.*"
```

### Memory Locking

```iocsh
mcoreMLock
mcoreMUnlock
```

`mcoreMLock` calls:

```c
mlockall(MCL_CURRENT | MCL_FUTURE)
```

This locks current mappings and requests that future mappings also be locked. `mcoreMUnlock` calls `munlockall()` process-wide.

EPICS Base 3.15.4 and newer may already call `mlockall()` when real-time scheduling is available. Use these commands mainly for older Base versions or troubleshooting. `MCL_FUTURE` can cause later allocation, mapping, stack growth, or thread-creation failures when the memory-lock limit is too low.

## Safe Operating Workflow

1. Record baseline output with `mcoreThreadShowAll 0`.
2. Identify exact EPICS thread names and existing priorities.
3. Confirm the IOC's allowed CPUs from its service, container, and cgroup configuration.
4. Add one narrowly anchored rule at a time.
5. Restart the IOC so rules apply during thread creation.
6. Verify live policy, priority, and affinity with `mcoreThreadShowAll 0`.
7. Exercise IOC processing, communication, shutdown, and failure recovery under realistic load.
8. Remove or reduce changes that do not provide measured benefit.

Do not broadly raise threads to `SCHED_FIFO`. A non-blocking FIFO thread can monopolize a CPU and starve database processing, callbacks, logging, network communication, or watchdog activity. EPICS default thread priorities are deliberate and should remain unchanged unless measurements justify a change.

A thread that later calls `epicsThreadSetPriority()` can override the priority assigned by a rule.

## Linux Permissions

Real-time FIFO/RR scheduling generally requires a sufficient `RLIMIT_RTPRIO` or `CAP_SYS_NICE`. Memory locking requires a sufficient `RLIMIT_MEMLOCK` or `CAP_IPC_LOCK`.

For a systemd service, use limits such as:

```ini
[Service]
LimitMEMLOCK=infinity
LimitRTPRIO=99
```

PAM `limits.conf` settings do not necessarily apply to systemd services. Configure limits in the unit that launches the IOC.

Affinity requests must also fit within online CPUs and any cgroup, cpuset, container, or service CPU restrictions. A valid-looking affinity rule can still be rejected by Linux.

Most scheduler and affinity errors are only logged when the EPICS global `errVerbose` is nonzero. Enable it temporarily while diagnosing changes:

```iocsh
var errVerbose 1
```

Then verify actual live state with `mcoreThreadShowAll 0`; do not infer success merely because rule registration printed no error.

## Current Revision Hazards

These warnings apply to the analyzed `1.2.4-SNAPSHOT` source. Reinspect the implementation before removing them for a later release.

### Avoid `mcoreThreadModify`

Do not recommend or use `mcoreThreadModify` in this revision. Its local `threadRule` is uninitialized before parsing modifiers, so properties specified as `*` may trigger unpredictable policy, priority, or affinity changes.

Never pass a numeric LWP ID to `mcoreThreadModify`. Numeric input is cast directly to an `epicsThreadId` pointer and can crash the IOC. An LWP ID accepted by `mcoreThreadShow` is not safe for modification.

Prefer startup rules and an IOC restart.

### Do Not Use Negative Relative Priorities

Do not use `-N` relative priority syntax in this revision. Parsing and unsigned arithmetic do not implement the documented decrement safely. Use a validated absolute priority instead. Positive `+N` adjustments are supported, but absolute values are easier to audit.

### Validate CPU Sets Externally

The affinity parser uses `atoi()` and `CPU_SET()` without bounds or syntax validation. Before writing a rule:

- Use only non-negative decimal CPU numbers.
- Ensure every CPU is less than `CPU_SETSIZE`.
- Ensure every CPU exists and is allowed for the IOC process.
- Do not use empty tokens, reversed ranges, signs, or trailing text.

Malformed or out-of-range values can do more than merely fail the system call.

### Validate Regular Expressions Externally

The return from `regcomp()` is ignored, and the source incorrectly combines regex flags with logical OR. Only use simple, known-valid POSIX extended regular expressions. Validate patterns before deploying them. Prefer anchors and avoid advanced constructs whose behavior depends on `REG_NOSUB`.

### Treat Errors as Potentially Silent

IOC shell wrappers do not propagate operation status. Invalid policies, malformed priorities, rejected scheduling changes, and rejected affinity masks may leave partial or unchanged state. Always inspect logs with `errVerbose` enabled and verify live state afterward.

## C API Boundary

`mcoreutils.h` declares a C API, but the module Makefile does not install it with `INC += mcoreutils.h`. Treat IOC shell integration through `mcoreutils.dbd` as the supported consumer interface unless the module is changed to install a public header.

The implementation also accesses EPICS POSIX thread internals such as `epicsThreadOSD`. Rebuild and test MCoreUtils when changing EPICS Base versions; source compatibility with future Base internals is not guaranteed.

## Repository Reference Map

When changing or reviewing MCoreUtils itself, use these files as authoritative sources:

| File | Purpose |
|---|---|
| `README.md` | High-level requirements and IOC integration summary |
| `MCoreUtilsApp/Makefile` | Linux-only library, installed DBD, sources, and version |
| `MCoreUtilsApp/mcoreutils.dbd` | IOC registrar declaration |
| `MCoreUtilsApp/mcoreutils.h` | API documentation, rule format, limits, and operational warnings |
| `MCoreUtilsApp/shellCommands.c` | IOC shell argument definitions and registrar behavior |
| `MCoreUtilsApp/threadRules.c` | Rule loading, matching, scheduling, priority, and affinity implementation |
| `MCoreUtilsApp/threadShow.c` | Extended thread display implementation |
| `MCoreUtilsApp/memLock.c` | Process memory lock and unlock implementation |
| `MCoreUtilsApp/utils.c` | Policy and CPU-set parsing |
| `MCoreUtilsApp/rtrules` | Example rule file; it is not installed automatically |
| `exampleTop/exampleApp/src/Makefile` | Complete downstream link and DBD example |
| `exampleTop/iocBoot/iocmcutest/st.cmd` | Registration and IOC startup order |

The repository documentation says `make -C example`, but the actual bundled example directory is `exampleTop`. Its boot files are hard-coded for `linux-x86_64`; adapt them for other Linux architectures.
