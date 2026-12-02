---
name: pydevsup-device-support
description: Create and modify EPICS Python device support with pyDevSup, including "Python Device" records, INP/OUT links, build functions, Record and Field access, I/O Intr scanning, asynchronous processing, parameter tables, alarms, arrays, IOC hooks, and startup integration. Use when working on pyDevSup Python modules, matching EPICS database files, or pyDevSup IOC configuration.
---

# pyDevSup Device Support

Use this repository's Python API to attach Python objects to EPICS records. Keep the Python module, database link, scan mode, and IOC startup sequence consistent.

## Start With Repository Context

Before changing code, inspect the relevant implementation and its matching database file. Use these as authoritative references:

- `documentation/interfaces.rst`: support object contract and link syntax
- `documentation/devsup.rst`: `Record`, `Field`, scan, alarm, and async APIs
- `documentation/ptable.rst`: parameter table model
- `documentation/environment.rst`: IOC integration, Python paths, and installation
- `devsupApp/src/devsup/db.py`: actual record, field, scan-list, and link behavior
- `devsupApp/src/devsup/dset.py`: `AsyncOffload`
- `devsupApp/src/devsup/ptable.py`: parameter table implementation
- `testApp/test1.py` through `testApp/test6.py`: focused examples
- `weatherApp/weather.py`: shared drivers, lifecycle hooks, timestamps, and I/O Intr

Do not assume generic Python EPICS, asyn, or StreamDevice conventions apply.

## Choose The Pattern

Use direct device support for behavior owned by one support object or a small shared driver. Use `devsup.ptable` when several records represent named parameters in shared state and need declarative change actions.

For direct support:

1. Define a module-level `build(record, args)` callable. A compatible class may be assigned directly, such as `build = Counter`.
2. Return an object with `process(record, reason)` and `detach(record)`.
3. Provide `allowScan(record)` if the record may use `SCAN="I/O Intr"`. Returning a scan list's `add` result is the normal implementation.
4. Pair the Python code with a record using `DTYP="Python Device"` and an `INST_IO` `INP` or `OUT` link.

Minimal example:

```python
class Counter(object):
    def __init__(self, record, args):
        self.step = int(args or 1)

    def process(self, record, reason):
        record.VAL += self.step

    def detach(self, record):
        pass


def build(record, args):
    return Counter(record, args)
```

```db
record(longin, "$(P)Count-I") {
    field(DTYP, "Python Device")
    field(INP,  "@counter 1")
    field(SCAN, "1 second")
}
```

The `build()` callable runs when device support is attached during record initialization or after a runtime link change. Validate arguments there and fail by raising an exception. Exceptions from support methods are printed by the IOC and processing failures are alarmed, so do not silently hide errors.

## Link Syntax

The normal link form is:

```db
field(INP, "@package.module remaining arguments")
```

Without `pySupportMod`, pyDevSup splits the link once: the first token is imported as the module and the remaining string, or `None`, becomes `args`.

Use an info tag when the module must be fixed independently of the link text:

```db
field(INP, "@remaining arguments")
info("pySupportMod", "package.module")
```

With `pySupportMod`, the complete link string after `@`, without further parsing, is passed as `args`.

A module specification may include `|attribute`:

```db
field(INP, "@package.module|Factory arguments")
```

pyDevSup imports `package.module`, resolves `Factory`, and calls its `build(record, args)` method. Confirm this indirection is necessary before using it.

Use `INP` for input record types and `OUT` for output record types. Core support covers `longin/out`, `ai/ao`, `stringin/out`, `bi/bo`, `mbbi/mbbo`, `mbbiDirect/mbboDirect`, `waveform`, `aai/aao`, and `calcout`. `lsi/lso` and `int64in/out` depend on the EPICS Base version. Check the installed DBD files when adding another type.

An `aSub` record may use the same support contract without `DTYP` or an `INP`/`OUT` device link:

```db
record(aSub, "$(P)Calculate") {
    field(SNAM, "python_asub")
    info("pySupportLink", "package.module arguments")
}
```

`pySupportLink` follows the same module and argument parsing rules. Unlike normal device support, the `aSub` support object is attached on the record's first processing. Use this path only when the application needs an `aSub` record's multiple inputs and outputs; inspect `iocBoot/iocFPM/fpm.db` and its Python support before extending it.

## Record And Field Access

Within `process()`, scalar fields may be read and written as attributes:

```python
record.VAL = value
record.UDF = 0
```

Use `record.field(name)` for metadata, arrays, or explicit access:

```python
field = record.field("VAL")
value = field.getval()
field.putval(value)
```

`getRecord(name)` returns a cached `Record` wrapper for another database record. Outside a device-support callback, use a record as a context manager when performing grouped direct field access:

```python
from devsup.db import getRecord

record = getRecord("device:state")
with record:
    record.VAL = 1
```

Do not keep a record lock while initiating synchronous processing.

### Arrays

For waveforms and array records, prefer the field API when modifying data in place:

```python
field = record.field("VAL")
buffer = field.getarray()
buffer[:count] = values[:count]
field.putarraylen(count)
```

`len(field)` is the allocated element count. `getarraylen()` is the current used length. Never write beyond the allocated length. If array data will be used after `process()` returns or in another thread, copy it while still in the safe record-processing context.

### Raw Conversion

Set `raw = True` on the support object when it directly handles `VAL` and record support must not perform normal `RVAL` conversion. This matters especially for `ai`, `ao`, `mbbi`, and `mbbo`. Omission means false. Do not set it routinely.

### Alarms And Time

Use exported status and severity constants with `record.setSevr()`:

```python
from devsup import COMM_ALARM, INVALID_ALARM

record.setSevr(INVALID_ALARM, COMM_ALARM)
```

Calling `record.setSevr()` with defaults marks processing invalid. Clear `UDF` after producing a valid value when the record type has that field. Use `record.setTime(timestamp)` only when the record is configured to accept a device timestamp, normally `TSE=-2`. The timestamp may be a POSIX float, `(seconds, nanoseconds)`, or supported datetime object.

## I/O Intr Scanning

Use `IOScanListThread` by default for notifications originating in driver threads or other uncertain lock contexts:

```python
from devsup.db import IOScanListThread

class Driver(object):
    def __init__(self):
        self.scan = IOScanListThread()

class Support(object):
    def __init__(self, record, args):
        self.driver = get_driver(args)
        self.allowScan = self.driver.scan.add

    def process(self, record, reason):
        if reason is not None:
            record.VAL = reason

    def detach(self, record):
        pass
```

Calling `scan.interrupt(reason=value)` processes attached records and passes the exact reason object to `process()`. Treat `reason is None` as ordinary record processing unless the design explicitly uses another convention.

`IOScanListBlock.interrupt()` synchronously processes records in the calling thread. Use it only when no record lock is held and blocking is acceptable. `IOScanListThread.interrupt()` queues work and is safe to call while record locks may be held.

`allowScan()` must return true to permit `SCAN="I/O Intr"`. `scan.add(record)` returns the corresponding removal callback; pyDevSup calls that callback when I/O Intr is disabled or before detachment. If records are added manually instead of through `allowScan`, remove them explicitly in `detach()`.

Never call `record.scan(sync=True)` or synchronous `IOScanListBlock.interrupt()` while holding any record lock, including from `process()`.

## Asynchronous Processing

Use asynchronous processing when work must complete after `process()` returns:

```python
import threading

COMPLETE = object()

class DelayedSupport(object):
    def __init__(self, record, args):
        self.timer = None
        self.result = None

    def process(self, record, reason):
        if reason is COMPLETE:
            record.VAL = self.result
            return

        self.result = record.VAL + 1
        self.timer = threading.Timer(
            0.2,
            record.asyncFinish,
            kwargs={"reason": COMPLETE},
        )
        record.asyncStart()
        self.timer.start()

    def detach(self, record):
        if self.timer is not None:
            self.timer.cancel()
```

Rules:

- Call `record.asyncStart()` only from `process()`.
- Call `record.asyncFinish(reason=...)` later, outside `process()` and outside record-lock contexts.
- Branch on `reason` to distinguish initial processing from completion.
- Cancel pending work in `detach()` where practical.
- Use `devsup.dset.AsyncOffload` when its input/output mapping and worker model fit instead of recreating that machinery.

## Driver Threads And IOC Lifecycle

Use `devsup.util.StoppableThread` for long-lived polling loops. Register startup and shutdown through hooks rather than starting arbitrary threads during import:

```python
from devsup.hooks import addHook
from devsup.util import StoppableThread

class Driver(StoppableThread):
    def __init__(self):
        super(Driver, self).__init__()
        addHook("AfterIocRunning", self.start)
        addHook("AtIocExit", self.join)

    def run(self):
        while self.shouldRun():
            self.poll()
            self.sleep(1.0)
```

`AtIocExit` hooks execute in reverse registration order. Ensure each started worker can stop promptly and is joined during shutdown. Avoid module import side effects beyond registration or explicit factory state.

## Parameter Tables

Use `devsup.ptable.TableBase` when a named table owns parameters shared by multiple records:

```python
import devsup.ptable as PT

class SumTable(PT.TableBase):
    A = PT.Parameter()
    B = PT.Parameter()
    Sum = PT.Parameter(iointr=True)
    inputs = PT.ParameterGroup([A, B])

    @inputs.allvalid
    def update(self):
        self.Sum.value = self.A.value + self.B.value
        self.Sum.notify()
```

Instantiate each table with a unique name before `iocInit()`:

```iocsh
py "import calculator"
py "calculator.SumTable(name='main')"
dbLoadRecords("db/calculator.db", "P=calc:,T=main")
iocInit()
```

Attach records with:

```db
field(OUT, "@devsup.ptable $(T) set A")
field(INP, "@devsup.ptable $(T) get Sum")
```

The full form is `@devsup.ptable <table> set|get <parameter> [optional info]`. `set` normally moves the record value into the parameter and runs actions. `get` moves the parameter into the record. A parameter must use `iointr=True` before `notify()` can trigger attached I/O Intr records. Setting a parameter to `None` represents an undefined value and causes invalid/UDF alarm behavior on reads.

Use `info("pyfield", "FIELD")` only when the table support should transfer through a field other than its default `VAL`.

## IOC Integration

For an external IOC module:

- Set `PYDEVSUP` in `configure/RELEASE`.
- Add `pyDevSup.dbd` to the IOC DBD.
- Link `pyDevSup$(PY_LD_VER)` into the IOC.
- Include `$(PYDEVSUP)/configure/CONFIG_PY` and `RULES_PY` where Python files are installed or extensions are built.
- Add Python source files to `PY += ...` in the relevant application Makefile.

The embedded interpreter starts during record/device registration. `py("...")` executes one Python line and `pyfile("...")` executes a script. Ensure modules, shared drivers, and parameter table instances needed by record attachment are importable and initialized before `iocInit()`.

The interpreter prepends the working directory and applicable module install paths to `sys.path`, but do not depend on an accidental launch directory. Install modules or configure startup paths deliberately.

## Verification

Review Python and database changes together:

- Every `Python Device` record uses a supported record type and the correct `INP` or `OUT` field.
- Every link resolves to an importable module or `module|attribute` with a callable `build`.
- `build(record, args)` accepts `None` when a link has no arguments, or rejects it intentionally.
- Support objects provide `process()` and `detach()`.
- I/O Intr records have a working `allowScan()` path.
- Shared drivers and tables exist before record attachment at `iocInit()`.
- Arrays respect allocated and active lengths.
- Async and scan operations obey record-lock constraints.
- Background threads stop and join at IOC exit.
- Failures set meaningful alarms and successful reads clear UDF where applicable.

For repository changes, add or update focused tests under `devsupApp/src/devsup/test/` when the behavior can run with `IOCHelper`. The project test target is `make nose` after the EPICS module has been built. Do not treat a plain Python import as sufficient because `devsup._dbapi` is a compiled extension tied to EPICS Base. Do not run a project build unless the user requests it; instead report the exact verification command they should run.
