---
name: ophyd-async
description: Write, modify, and test Python devices using ophyd-async with EPICS Channel Access (CA), PV Access (PVA), or PVI. Use when working with EpicsDevice, PvSuffix, EPICS signals, Bluesky device verbs, or ophyd-async mock testing. Do not use for Tango or other control-system backends.
---

# ophyd-async EPICS Devices

Use this skill to implement Python device support with ophyd-async's EPICS CA and PVA layers. Keep the implementation at the public ophyd-async API level. Do not introduce Tango, FastCS, or backend internals unless the task explicitly concerns ophyd-async itself.

## Establish Context First

Before editing:

1. Read the project's dependency and style configuration.
2. Search for an existing device for the same hardware or a nearby implementation with the same behavior.
3. Check the installed/current ophyd-async API instead of relying on older ophyd or ophyd-async examples from memory.
4. Identify the IOC interface: PV prefix, suffixes, access direction, EPICS types, enum choices, units, precision, completion behavior, and whether CA, PVA, or PVI is required.
5. Identify the Bluesky protocols the device must implement, such as readable, configurable, triggerable, movable, stageable, or detector protocols.

When working in the ophyd-async repository itself, use these as primary references:

- `src/ophyd_async/epics/core/__init__.py`: public EPICS exports
- `src/ophyd_async/epics/demo/`: canonical device examples
- `src/ophyd_async/epics/testing/_devices.py`: CA/PVA datatype examples
- `docs/tutorials/implementing-devices.md`: device construction
- `docs/tutorials/writing-tests-for-devices.md`: mock testing
- `docs/how-to/interact-with-signals.md`: signal operations
- `docs/explanations/device-connection-strategies.md`: connection choices

## Install and Import

Select the transport dependency explicitly:

```bash
pip install "ophyd-async[ca]"       # aioca
pip install "ophyd-async[pva]"      # p4p
pip install "ophyd-async[ca,pva]"   # both
```

Import generic device, signal, status, and testing APIs from `ophyd_async.core`. Import EPICS construction APIs from `ophyd_async.epics.core`:

```python
from ophyd_async.core import SignalR, SignalRW, SignalW, StandardReadable
from ophyd_async.epics.core import EpicsDevice, PvSuffix
```

Do not import new code from `ophyd_async.epics.signal`; that compatibility module is deprecated. Do not use `SignalX` or `epics_signal_x`; use `TriggerableCommand` or `epics_triggerable_command`.

## Select CA or PVA

Use an explicit URI scheme whenever transport choice matters:

```python
device = TemperatureController("ca://BL01:TEMP:")
device = TemperatureController("pva://BL01:TEMP:")
```

The same declarative class can normally support either transport. If both extras are installed, an unqualified static PV uses CA; if only PVA is installed, it uses PVA. Prefer an explicit scheme for deterministic static connections. Do not mix `ca://` and `pva://` read/write PVs in one signal.

Use PVA when the IOC exposes PVA-only structures such as NTTable, NTNDArray, or PVI. CA and PVA both support common scalar, enum, and waveform use cases, but their exact datatype capabilities differ. PVI is an exception to the explicit-scheme rule: currently pass a bare prefix to `with_pvi=True`, not a `pva://` prefix.

## Prefer Declarative Devices

For a fixed EPICS interface, declare typed children and relative PV suffixes. Combine `StandardReadable` with `EpicsDevice` when the device should compose readings for Bluesky:

```python
from typing import Annotated as A

from ophyd_async.core import SignalR, SignalRW, StandardReadable, StrictEnum
from ophyd_async.core import StandardReadableFormat as Format
from ophyd_async.epics.core import EpicsDevice, PvSuffix


class ControlMode(StrictEnum):
    MANUAL = "Manual"
    AUTO = "Auto"


class TemperatureController(StandardReadable, EpicsDevice):
    temperature: A[
        SignalR[float],
        PvSuffix("Temperature_RBV"),
        Format.HINTED_UNCACHED_SIGNAL,
    ]
    setpoint: A[SignalRW[float], PvSuffix.rbv("Setpoint")]
    mode: A[
        SignalRW[ControlMode],
        PvSuffix("Mode"),
        Format.CONFIG_SIGNAL,
    ]
```

Instantiate it with the device prefix:

```python
controller = TemperatureController("ca://BL01:TEMP:", name="controller")
await controller.connect()
```

Use `StandardReadableFormat` deliberately:

- `HINTED_UNCACHED_SIGNAL`: primary point-by-point value that should be hinted.
- `UNCACHED_SIGNAL`: point-by-point value that should not be hinted.
- `HINTED_SIGNAL`: subscribed/cached primary data when caching is appropriate.
- `CONFIG_SIGNAL`: configuration read once around a run.
- `CHILD`: merge a readable child device into its parent.

Do not add every signal to `read()`. Separate primary data from configuration and internal control signals.

## Address PVs Correctly

For `SignalRW`:

```python
same_pv: A[SignalRW[float], PvSuffix("Value")]
standard_rbv: A[SignalRW[float], PvSuffix.rbv("Value")]
separate_pvs: A[
    SignalRW[float],
    PvSuffix(read_suffix="Value_RBV", write_suffix="Value:SP"),
]
```

For `SignalR`, specify the actual read suffix:

```python
readback: A[SignalR[float], PvSuffix("Value_RBV")]
```

Do not use `PvSuffix.rbv()` on a read-only signal. For write-only values, use `SignalW[T]`.

Use `EpicsOptions` as declarative metadata only when IOC put-completion behavior requires it:

```python
from ophyd_async.epics.core import EpicsOptions

stop_: A[
    SignalW[int],
    PvSuffix("Stop.PROC"),
    EpicsOptions(wait=False),
]
```

The default `wait=True` is completion-aware. `wait` may also be a callable that selects behavior from the value being written.

## Model Datatypes Explicitly

Use the Python annotation to state the expected live EPICS datatype. Connection validates it against the PV.

Common annotation fragments include:

```python
SignalR[bool]
SignalRW[int]
SignalRW[float]
SignalRW[str]
SignalRW[MyStrictEnum]
SignalR[Array1D[np.float64]]
SignalR[Sequence[str]]
```

Import `Sequence` from `collections.abc`, `numpy as np`, and `Array1D` from `ophyd_async.core`; define `MyStrictEnum` as a `StrictEnum` whose values exactly match the IOC.

For PVA, `Table` subclasses support NTTable. Model NTNDArray as `SignalR[np.ndarray]`; writing NTNDArray is not supported. Check current PVA examples before declaring structured types.

Choose enum strictness intentionally:

- `StrictEnum`: Python choices must exactly match IOC choices.
- `SubsetEnum`: Python choices may be a subset of IOC choices; an IOC choice outside the subset is returned as a raw string.
- `SupersetEnum`: Python choices may include additional choices.
- `str`: preserve enum strings without a typed Python enum.

Do not guess enum labels or capitalization. Obtain them from the IOC/database or a live connection.

## Represent Actions as Commands

A PV that causes an action is a command, not a value signal:

```python
from ophyd_async.core import TriggerableCommand

class Controller(EpicsDevice):
    reset: A[TriggerableCommand, PvSuffix("Reset.PROC")]
```

Execute it with:

```python
await controller.reset.trigger()
```

EPICS declarative commands write integer `1` and support trigger-style no-argument, no-return operations. CA command PVs must be scalar integer-like or enum values; PVA command PVs must be scalar boolean, integer-like, or enum values. Do not use commands for float, string, or array PVs, and do not model typed RPC calls as EPICS commands. When a different integer trigger value is required, use procedural `epics_triggerable_command(pv, execute_value=...)`.

## Compose Child Devices

Declare a fixed set of child devices with suffixes:

```python
class Stage(StandardReadable, EpicsDevice):
    x: A[Axis, PvSuffix("X:"), Format.CHILD]
    y: A[Axis, PvSuffix("Y:"), Format.CHILD]
```

A static declarative EPICS child requires `PvSuffix` unless PVI supplies its address.

Construct runtime-sized collections procedurally with `DeviceVector`:

```python
from ophyd_async.core import DeviceVector

class Detector(StandardReadable, EpicsDevice):
    def __init__(self, prefix: str, channels: int, name: str = "") -> None:
        with self.add_children_as_readables():
            self.channel = DeviceVector(
                {i: Channel(f"{prefix}{i}:") for i in range(1, channels + 1)}
            )
        super().__init__(prefix=prefix, name=name)
```

Prefer declarative construction for fixed structure. Use procedural construction only when runtime values or arbitrary Python logic determine the children. Create procedural children before `super().__init__()` when practical.

## Use Procedural Signals When Needed

A plain `Device` or hybrid implementation can create signals directly:

```python
from ophyd_async.core import Device
from ophyd_async.epics.core import (
    epics_signal_r,
    epics_signal_rw,
    epics_signal_rw_rbv,
    epics_signal_w,
    epics_triggerable_command,
)


class LegacyController(Device):
    def __init__(self, prefix: str, name: str = "") -> None:
        self.readback = epics_signal_r(float, f"{prefix}Value_RBV")
        self.setpoint = epics_signal_rw_rbv(float, f"{prefix}Value")
        self.enable = epics_signal_w(bool, f"{prefix}Enable")
        self.reset = epics_triggerable_command(f"{prefix}Reset.PROC")
        super().__init__(name=name)
```

Supply explicit datatypes. Prefer the declarative form for static interfaces because it centralizes typing and addressing.

## Implement Bluesky Verbs Asynchronously

Call signal and command APIs rather than backend methods:

```python
value = await device.readback.get_value()
await device.setpoint.set(2.5)
await device.reset.trigger()
```

Use helpers such as `observe_value`, `wait_for_value`, `set_and_wait_for_value`, and `set_and_wait_for_other_value` rather than polling loops.

Wrap async Bluesky verbs in a status:

```python
from ophyd_async.core import AsyncStatus

class TriggeringDevice(StandardReadable, EpicsDevice):
    start: A[TriggerableCommand, PvSuffix("Start.PROC")]

    @AsyncStatus.wrap
    async def trigger(self):
        await self.start.trigger()
```

Use `WatchableAsyncStatus` only for operations with meaningful progress updates. For ordinary setpoint/readback motion, prefer `StandardMovable` plus `MovableLogic`. For file-writing detectors, prefer `StandardDetector` and its trigger/acquire/data logic; pass an `EpicsDeviceConnector` or `PviDeviceConnector` into it rather than creating a `StandardDetector, EpicsDevice` multiple-inheritance class. Inspect existing implementations before creating custom protocol machinery.

Avoid signal or child names that shadow Bluesky verbs such as `set`, `read`, `trigger`, or `stop`; use names such as `stop_`.

## Connect in the Right Context

In async application or test setup:

```python
from ophyd_async.core import init_devices

async with init_devices():
    controller = TemperatureController("ca://BL01:TEMP:")
```

This names top-level devices from variable names and connects them in parallel. Direct connection is also valid:

```python
controller = TemperatureController("pva://BL01:TEMP:", name="controller")
await controller.connect(timeout=10.0)
```

Inside a Bluesky plan, use `ophyd_async.plan_stubs.ensure_connected`; do not call `init_devices()` in the plan. Keep device connection and RunEngine work on the same event loop. Do not use synchronous `with init_devices()` unless an appropriate RunEngine event loop already exists.

## Use PVI Only When the IOC Publishes It

PVI is PVA-based device introspection. Use it only when a compatible `PREFIX:PVI` structure exists:

```python
class PviController(EpicsDevice):
    value: SignalRW[float]
    reset: TriggerableCommand


controller = PviController("BL01:CTRL:", with_pvi=True)
await controller.connect()
```

PVI can provide signal and child addresses, so `PvSuffix` may be omitted. Currently use a bare prefix as shown above, not `pva://BL01:CTRL:`. Do not assume a generic EPICS IOC supports PVI, and do not use PVI as CA discovery.

Mock connection does not validate the IOC-published PVI topology or addresses. Use a supplied `PviTree` in focused connector tests or a real IOC system test to verify discovery; `init_devices(mock=True)` only exercises the annotated mock shape.

## Test Without Hardware

Default to mock-connected unit tests through public device behavior:

```python
from ophyd_async.core import get_mock_put, init_devices, set_mock_value


async def test_controller_sets_demand():
    async with init_devices(mock=True):
        controller = TemperatureController("ca://TEST:")

    set_mock_value(controller.temperature, 20.0)
    assert await controller.temperature.get_value() == 20.0

    await controller.setpoint.set(21.5)
    get_mock_put(controller.setpoint).assert_awaited_once_with(21.5)
```

Useful helpers from `ophyd_async.core` include:

- `set_mock_value`, `set_mock_values`, `set_mock_units`, `set_mock_precision`
- `get_mock_put`, `get_mock_execute`, `get_mock`
- `callback_on_mock_put`, `callback_on_mock_execute`
- `set_mock_put_proceeds`, `mock_puts_blocked`
- `DeviceMock`, `default_mock_class`

Useful assertions from `ophyd_async.testing` include `assert_reading`, `assert_configuration`, `assert_value`, `assert_has_calls`, and `StatusWatcher`.

Prefer configuring mock signals so the real public verb completes over replacing the verb. Test a multi-step happy path as one public lifecycle, then add small tests for ordering errors, invalid limits, or injected failures. Do not access private attributes when a public operation exposes the behavior.

Mock mode does not automatically reproduce relationships between separate IOC PVs. Use `callback_on_mock_put` or a reusable `DeviceMock` when writing one signal should update another readback.

## Validate the Result

For each implementation, verify:

1. Imports use current public modules.
2. The selected CA/PVA dependency is declared.
3. Explicit protocol prefixes are used where deterministic transport matters.
4. PV suffixes and read/write direction match the IOC.
5. Datatypes and enum choices match live metadata.
6. Read and configuration composition matches Bluesky expectations.
7. Async verbs return appropriate statuses and await hardware completion.
8. Mock tests exercise public behavior and inspect hardware writes.
9. Focused lint, type checks, and tests pass according to the host repository's commands.
10. Real IOC tests are kept separate from unit tests and are run only when the required IOC/environment is available.

## Avoid These Errors

- Copying ophyd v1 patterns such as `Component`, `EpicsSignal`, or synchronous device methods.
- Importing from deprecated `ophyd_async.epics.signal`.
- Using Tango/FastCS APIs in an EPICS implementation.
- Omitting a protocol when behavior must be deterministic.
- Mixing CA and PVA endpoints in one read/write signal.
- Using `PvSuffix.rbv()` for `SignalR`.
- Modeling action PVs as readable values.
- Assuming PVI exists on every IOC.
- Guessing PV types, enum choices, suffixes, or put-completion semantics.
- Blocking the event loop with synchronous waits or hand-written polling.
- Testing implementation details instead of public Bluesky behavior.
