---
name: ophyd
description: Write Python ophyd device abstractions for EPICS and Bluesky, including signals, components, positioners, status objects, staging, triggering, and device composition.
---

# Ophyd Skill

Write Python code using the ophyd library to create EPICS device abstractions for the Bluesky data acquisition framework.

## Overview

Ophyd provides an abstraction layer between EPICS control systems and experiment orchestration code (typically Bluesky). It groups PVs into logical devices with high-level interfaces like `read()`, `set()`, `trigger()`, and `stage()`.

**Core design patterns:**
- **Component descriptors** declaratively define device structure
- **Kind system** categorizes readings (primary, config, omitted, hinted)
- **Status objects** track async operations (moves, acquisitions, etc.)
- **Multiple inheritance** combines Device (structure) + PositionerBase (motion interface)

## File Locations

**Core base classes:**
- `ophyd.ophydobj.OphydObject` - Root base class (line 115)
- `ophyd.signal.Signal` - Signal base (line 79)
- `ophyd.signal.EpicsSignal` - EPICS PV signal (line 1682)
- `ophyd.signal.EpicsSignalRO` - Read-only EPICS signal (line 1603)
- `ophyd.device.Device` - Device container (line 785)
- `ophyd.device.Component` - Component descriptor (line 111)
- `ophyd.positioner.PositionerBase` - Positioner interface (line 16)
- `ophyd.positioner.SoftPositioner` - Software positioner (line 228)
- `ophyd.pv_positioner.PVPositioner` - Multi-PV positioner (line 19)
- `ophyd.pv_positioner.PVPositionerPC` - Put completion variant (line 296)
- `ophyd.pv_positioner.PVPositionerComparator` - Comparator-based done (line 329)
- `ophyd.pv_positioner.PVPositionerIsClose` - isclose() comparison (line 435)
- `ophyd.pv_positioner.PVPositionerDone` - Explicit done signal (line 543)
- `ophyd.pseudopos.PseudoPositioner` - Pseudo/real coordinate transform
- `ophyd.pseudopos.PseudoSingle` - Pseudo axis component
- `ophyd.epics_motor.EpicsMotor` - EPICS motor record (line 20)

## Standard Imports

```python
from ophyd import Device, Component as Cpt
from ophyd import Signal, EpicsSignal, EpicsSignalRO
from ophyd import Kind
from ophyd import PVPositioner, PVPositionerPC, PVPositionerComparator
from ophyd import PVPositionerIsClose, PVPositionerDone
from ophyd import EpicsMotor, SoftPositioner
from ophyd import Status, DeviceStatus, SubscriptionStatus
from ophyd.device import FormattedComponent as FCpt
from ophyd.device import DynamicDeviceComponent as DDCpt
from ophyd.positioner import PositionerBase
from ophyd.pseudopos import PseudoPositioner, PseudoSingle
from ophyd.pseudopos import pseudo_position_argument, real_position_argument
```

## Creating Device Subclasses

### Basic Device Pattern

Subclass `Device` and define components using `Component` (aliased as `Cpt`). The prefix is combined with suffix to form full PV names.

```python
from ophyd import Device, Component as Cpt, EpicsSignal, EpicsSignalRO

class RandomWalk(Device):
    x = Cpt(EpicsSignalRO, 'x')
    dt = Cpt(EpicsSignal, 'dt')

random_walk = RandomWalk('random-walk:horiz:', name='random_walk_horiz')
random_walk.wait_for_connection()
```

**Component signature:**
```python
Component(
    cls,              # Signal or Device class to instantiate
    suffix='',        # PV suffix appended to parent prefix
    kind=Kind.normal, # Reading category
    lazy=False,       # Lazy instantiation
    **kwargs          # Passed to cls.__init__()
)
```

### Kind System

Controls how signals are read:

- `Kind.normal` (default) - Included in `read()`
- `Kind.config` - Included in `read_configuration()` (read once per run)
- `Kind.hinted` - Primary readings for plotting
- `Kind.omitted` - Never read automatically

```python
class MyDevice(Device):
    readback = Cpt(EpicsSignalRO, '.RBV', kind='hinted')
    setpoint = Cpt(EpicsSignal, '.VAL', kind='normal')
    velocity = Cpt(EpicsSignal, '.VELO', kind='config')
    debug_flag = Cpt(EpicsSignal, '.DEBUG', kind='omitted')
```

Can also set kind after instantiation:
```python
device.velocity.kind = Kind.config
device.velocity.kind = 'config'  # String alias accepted
```

### FormattedComponent

For PV names that depend on device initialization parameters:

```python
from ophyd.device import FormattedComponent as FCpt

class MultiChannelDevice(Device):
    ch = FCpt(EpicsSignal, '{prefix}Ch{channel_num}')
    
    def __init__(self, prefix, channel_num, **kwargs):
        self.channel_num = channel_num
        super().__init__(prefix, **kwargs)

dev = MultiChannelDevice('DEVICE:', channel_num=3, name='dev')
# Creates signal with PV 'DEVICE:Ch3'
```

### DynamicDeviceComponent

For components created dynamically based on runtime information:

```python
from ophyd.device import DynamicDeviceComponent as DDCpt

class DynamicChannelDevice(Device):
    @DDCpt
    def channels(self):
        num_channels = self.num_channels_signal.get()
        defn = {f'ch{i}': (EpicsSignal, f'Ch{i}', {})
                for i in range(num_channels)}
        return defn
```

### Nested Devices

Components can contain other devices:

```python
class SubDevice(Device):
    x = Cpt(EpicsSignal, 'X')
    y = Cpt(EpicsSignal, 'Y')

class MainDevice(Device):
    stage1 = Cpt(SubDevice, 'Stage1:')
    stage2 = Cpt(SubDevice, 'Stage2:')

main = MainDevice('SYSTEM:', name='main')
# Creates PVs: SYSTEM:Stage1:X, SYSTEM:Stage1:Y, SYSTEM:Stage2:X, SYSTEM:Stage2:Y
```

### read_attrs and configuration_attrs

Control which components are included in reads:

```python
class MyDevice(Device):
    a = Cpt(EpicsSignal, 'A')
    b = Cpt(EpicsSignal, 'B')
    c = Cpt(EpicsSignal, 'C')
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.read_attrs = ['a', 'b']  # Only read a and b
        self.configuration_attrs = ['c']  # c in read_configuration()
```

Alternatively, use `kind` parameter in Components (preferred).

## Creating Positioner Subclasses

Positioners are devices that can be "moved" to a position. They inherit from `PositionerBase` which provides:
- `set(value, *, timeout=None, **kwargs)` - Returns Status object
- `move(position, wait=True, **kwargs)` - Convenience wrapper
- `stop(*, success=False)` - Halt motion
- `position` property - Current position
- `limits` property - (low, high) soft limits

### PVPositioner - Basic Multi-PV Positioner

Use when a positioner is controlled by multiple PVs (setpoint, readback, done, etc.). **Cannot be instantiated directly** - must subclass.

**Required attributes:**
- `setpoint` or `readback` - At least one must be defined
- `done` signal OR `put_complete=True` - Motion completion indicator

**Optional attributes:**
- `actuate` - Signal to trigger motion (sent `actuate_value`)
- `stop_signal` - Signal to halt motion (sent `stop_value`)

```python
from ophyd import PVPositioner, Component as Cpt, EpicsSignal, EpicsSignalRO

class CS700TemperatureController(PVPositioner):
    setpoint = Cpt(EpicsSignal, 'T-SP')
    readback = Cpt(EpicsSignalRO, 'T-I')
    done = Cpt(EpicsSignalRO, 'Cmd-Busy')
    stop_signal = Cpt(EpicsSignal, 'Cmd-Cmd')
    
    done_value = 0      # Value when motion complete
    stop_value = 1      # Value sent to stop_signal

prefix = 'XF:28IDC-ES:1{Env:01}'
cs700 = CS700TemperatureController(prefix, name='cs700')
cs700.move(350.0, wait=True)
```

**Initialization parameters:**
```python
PVPositioner(
    prefix='',
    limits=None,        # (low, high) soft limits
    name=None,
    egu='',            # Engineering units
    settle_time=0.0,   # Extra delay after done before Status completes
    timeout=None,      # Default timeout for moves
    **kwargs
)
```

**Motion flow:**
1. `move()` called
2. `setpoint` is written with target value
3. If `actuate` exists, `actuate_value` is sent to it
4. `done` signal monitored until it equals `done_value`
5. Wait `settle_time` seconds
6. Status object completes

**Common error:** Forgetting to define `done` without setting `put_complete=True`:
```python
class BadPositioner(PVPositioner):
    setpoint = Cpt(EpicsSignal, '.VAL')
    # ERROR: No done signal and put_complete=False
```
Raises: `ValueError: A "done" Signal must be provided or use PVPositionerPC`

### PVPositionerPC - Put Completion Variant

Uses EPICS put completion instead of a done signal. The put to `actuate` (if present) or `setpoint` waits for EPICS callback.

```python
from ophyd import PVPositionerPC, Component as Cpt, EpicsSignal, EpicsSignalRO

class SimplePCPositioner(PVPositionerPC):
    setpoint = Cpt(EpicsSignal, '.VAL')
    readback = Cpt(EpicsSignalRO, '.RBV')
    # No done signal needed

pos = SimplePCPositioner('MY:MOTOR', name='pos')
```

Can still include `done` signal for additional monitoring:
```python
class PCWithDone(PVPositionerPC):
    setpoint = Cpt(EpicsSignal, '.VAL')
    readback = Cpt(EpicsSignalRO, '.RBV')
    done = Cpt(EpicsSignalRO, '.MOVN')
    done_value = 0
```

### PVPositionerComparator - Custom Done Logic

Use when done state requires custom comparison logic. Subclass and implement `done_comparator(readback, setpoint)`.

```python
from ophyd.pv_positioner import PVPositionerComparator
from ophyd import Component as Cpt, EpicsSignal, EpicsSignalRO
from enum import IntEnum, unique

@unique
class SetpointCmd(IntEnum):
    CLOSE_VALVE = 1
    OPEN_VALVE = 2

@unique
class ReadbackStatus(IntEnum):
    UNKNOWN = 0
    INVALID = 1
    CLOSED = 2
    OPEN = 3
    MOVING = 4

class Shutter(PVPositionerComparator):
    setpoint = Cpt(EpicsSignal, ':OPEN_CLOSE_CMD')
    readback = Cpt(EpicsSignalRO, ':OPEN_CLOSE_STATUS')
    
    def __init__(self, prefix, *, name, **kwargs):
        kwargs['limits'] = (SetpointCmd.CLOSE_VALVE, SetpointCmd.OPEN_VALVE)
        super().__init__(prefix, name=name, **kwargs)
    
    def done_comparator(self, readback, setpoint):
        """Return True when motion complete, False otherwise"""
        return readback != ReadbackStatus.MOVING
```

**Key method:**
```python
def done_comparator(self, readback, setpoint) -> bool:
    """
    Called each time readback changes.
    
    Parameters
    ----------
    readback : any
        Current value of self.readback
    setpoint : any
        Target value sent to self.setpoint
    
    Returns
    -------
    bool
        True if motion is complete, False otherwise
    """
```

### PVPositionerIsClose - Tolerance-Based Completion

Convenience subclass of `PVPositionerComparator` using `numpy.isclose()`. Done when readback is close to setpoint within tolerance.

```python
from ophyd import PVPositionerIsClose, Component as Cpt, EpicsSignal, EpicsSignalRO

class PrecisionPositioner(PVPositionerIsClose):
    setpoint = Cpt(EpicsSignal, '.VAL')
    readback = Cpt(EpicsSignalRO, '.RBV')
    
    atol = 0.01  # Absolute tolerance
    rtol = 0.0   # Relative tolerance

pos = PrecisionPositioner('MY:POSITIONER', name='pos')
# Done when abs(readback - setpoint) <= atol + rtol * abs(setpoint)
```

**Tolerance attributes:**
- `atol` - Absolute tolerance (default: 0.0)
- `rtol` - Relative tolerance (default: 1e-5)

Uses `numpy.isclose(readback, setpoint, atol=self.atol, rtol=self.rtol)`.

### PVPositionerDone - Explicit Done Signal

Alias for standard `PVPositioner` requiring explicit `done` signal. No functional difference, just clearer intent.

```python
from ophyd import PVPositionerDone, Component as Cpt, EpicsSignal, EpicsSignalRO

class ExplicitDonePositioner(PVPositionerDone):
    setpoint = Cpt(EpicsSignal, '.VAL')
    readback = Cpt(EpicsSignalRO, '.RBV')
    done = Cpt(EpicsSignalRO, '.DMOV')
    done_value = 1
```

### EpicsMotor - EPICS Motor Record

Pre-built device for EPICS motor record. Uses `Device + PositionerBase` multiple inheritance.

```python
from ophyd import EpicsMotor

motor = EpicsMotor('IOC:m1', name='motor')
motor.move(10.0, wait=True)
motor.stop()

print(motor.position)
print(motor.limits)
print(motor.velocity.get())
```

**Key components:**
- `user_readback` (.RBV) - Kind.hinted
- `user_setpoint` (.VAL) - Kind.normal
- `velocity` (.VELO) - Kind.config
- `acceleration` (.ACCL) - Kind.config
- `motor_done_move` (.DMOV) - Kind.omitted
- `motor_is_moving` (.MOVN) - Kind.omitted
- `motor_stop` (.STOP) - Kind.omitted
- `home_forward` (.HOMF) - Kind.omitted
- `home_reverse` (.HOMR) - Kind.omitted

**Home methods:**
```python
motor.home('forward', wait=True)
motor.home('reverse', wait=True)
```

### Custom Positioner with Device + PositionerBase

For motor-like devices not backed by EPICS motor record:

```python
from ophyd import Device, Component as Cpt, EpicsSignal, EpicsSignalRO
from ophyd.positioner import PositionerBase
from ophyd import Status

class CustomMotor(Device, PositionerBase):
    user_readback = Cpt(EpicsSignalRO, '.RBV', kind='hinted')
    user_setpoint = Cpt(EpicsSignal, '.VAL')
    done_moving = Cpt(EpicsSignalRO, '.DMOV')
    
    @property
    def position(self):
        return self.user_readback.get()
    
    def set(self, value, *, timeout=None, **kwargs):
        """Set position and return Status"""
        status = Status(self, timeout=timeout)
        
        def done_callback(value, **kwargs):
            if value == 1:
                status.set_finished()
        
        self.done_moving.subscribe(done_callback, run=False)
        self.user_setpoint.put(value)
        return status
    
    def stop(self, *, success=False):
        self.user_setpoint.put(self.position)
        super().stop(success=success)
```

**Must implement:**
- `position` property - Current position readback
- `set(value, *, timeout=None, **kwargs)` - Return Status object
- `stop(*, success=False)` - Halt motion

**Inherited from PositionerBase:**
- `move(position, wait=True, **kwargs)` - Calls `set()` and optionally waits
- Subscription types: `SUB_START`, `SUB_DONE`, `SUB_READBACK`

### SoftPositioner - Software-Only Positioner

Positioner with no physical hardware. Useful for testing or as component of PseudoPositioner.

```python
from ophyd import SoftPositioner

soft = SoftPositioner(name='soft', init_pos=0.0)
soft.move(5.0, wait=True)  # Completes immediately
print(soft.position)  # 5.0
```

**Parameters:**
- `init_pos` - Initial position (default: 0)
- `limits` - (low, high) soft limits
- `egu` - Engineering units
- `name` - Device name

Can add artificial move delay:
```python
from ophyd.positioner import SoftPositioner

class SlowSoftPositioner(SoftPositioner):
    def set(self, value, **kwargs):
        status = super().set(value, **kwargs)
        # Add custom delay logic
        return status
```

## PseudoPositioner - Coordinate Transformations

Relates pseudo (virtual) axes to real (physical) axes via forward/inverse calculations. Common use case: HKL diffractometer.

**Architecture:**
- Pseudo axes: `PseudoSingle` components
- Real axes: Any `PositionerBase` subclass (motors, soft positioners, etc.)
- Transform methods: `forward()` (pseudo → real) and `inverse()` (real → pseudo)

```python
from ophyd.pseudopos import PseudoPositioner, PseudoSingle
from ophyd.pseudopos import pseudo_position_argument, real_position_argument
from ophyd import Component as Cpt, SoftPositioner

class Pseudo3x3(PseudoPositioner):
    # Pseudo axes
    px = Cpt(PseudoSingle, limits=(-10, 10), egu='mm')
    py = Cpt(PseudoSingle, limits=(-10, 10), egu='mm')
    pz = Cpt(PseudoSingle, egu='mm')
    
    # Real axes (can be EpicsMotor, SoftPositioner, etc.)
    rx = Cpt(SoftPositioner, init_pos=0.0)
    ry = Cpt(SoftPositioner, init_pos=0.0)
    rz = Cpt(SoftPositioner, init_pos=0.0)
    
    @pseudo_position_argument
    def forward(self, pseudo_pos):
        """Transform pseudo → real coordinates"""
        return self.RealPosition(
            rx=-pseudo_pos.px,
            ry=-pseudo_pos.py,
            rz=-pseudo_pos.pz
        )
    
    @real_position_argument
    def inverse(self, real_pos):
        """Transform real → pseudo coordinates"""
        return self.PseudoPosition(
            px=-real_pos.rx,
            py=-real_pos.ry,
            pz=-real_pos.rz
        )

p3 = Pseudo3x3(name='p3')
p3.wait_for_connection()

# Move in pseudo coordinates
p3.move(px=1, py=2, pz=3, wait=True)

# Real motors moved to rx=-1, ry=-2, rz=-3
print(p3.rx.position, p3.ry.position, p3.rz.position)  # -1, -2, -3
print(p3.px.position, p3.py.position, p3.pz.position)  # 1, 2, 3
```

**Decorators enable flexible calling:**
```python
# Positional args
p3.forward(1, 2, 3)

# Tuple
p3.forward((1, 2, 3))

# Named tuple
p3.forward(p3.PseudoPosition(1, 2, 3))

# Kwargs
p3.forward(px=1, py=2, pz=3)
```

**PseudoSingle component:**
```python
PseudoSingle(
    limits=None,    # (low, high) soft limits
    egu='',        # Engineering units
    **kwargs
)
```

**Named tuples available:**
- `self.PseudoPosition` - Holds pseudo axis values
- `self.RealPosition` - Holds real axis values

**Real axes restrictions:**
- Can be any `PositionerBase` subclass
- Cannot be `PseudoSingle`
- Often `EpicsMotor`, `SoftPositioner`, or custom positioners

### Complex PseudoPositioner Example

```python
from ophyd.pseudopos import PseudoPositioner, PseudoSingle
from ophyd.pseudopos import pseudo_position_argument, real_position_argument
from ophyd import Component as Cpt, EpicsMotor
import numpy as np

class TwoTheta2Theta(PseudoPositioner):
    """Diffractometer with coupled 2θ/θ motion"""
    
    # Pseudo axes
    two_theta = Cpt(PseudoSingle, limits=(0, 180), egu='deg')
    
    # Real axes
    theta = Cpt(EpicsMotor, 'Theta}Mtr')
    detector_arm = Cpt(EpicsMotor, 'DetArm}Mtr')
    
    @pseudo_position_argument
    def forward(self, pseudo_pos):
        """2θ = 2 * θ (coupled motion)"""
        two_theta = pseudo_pos.two_theta
        return self.RealPosition(
            theta=two_theta / 2.0,
            detector_arm=two_theta
        )
    
    @real_position_argument
    def inverse(self, real_pos):
        """Read 2θ from detector arm"""
        return self.PseudoPosition(
            two_theta=real_pos.detector_arm
        )

diff = TwoTheta2Theta('DIFFRACTOMETER:', name='diff')
diff.move(two_theta=45.0, wait=True)
# Moves theta to 22.5°, detector_arm to 45.0°
```

## Custom Signal Subclasses

### Basic Signal Subclass

Override `get()`, `put()`, or `subscribe()` for custom behavior:

```python
from ophyd import Signal

class ConstantSignal(Signal):
    def __init__(self, value, **kwargs):
        super().__init__(**kwargs)
        self._constant_value = value
    
    def get(self, **kwargs):
        return self._constant_value
    
    def put(self, value, **kwargs):
        raise ReadOnlyError("Cannot write to constant signal")

const = ConstantSignal(42, name='const')
print(const.get())  # 42
```

### DerivedSignal - Transformed Signal

Signal whose value is derived from another signal with transformations on read/write:

```python
from ophyd.signal import DerivedSignal, EpicsSignal

class ScaledSignal(DerivedSignal):
    """Signal scaled by a factor"""
    
    def __init__(self, parent_signal, scale_factor, **kwargs):
        super().__init__(derived_from=parent_signal, **kwargs)
        self.scale_factor = scale_factor
    
    def forward(self, value):
        """Transform on write (user → parent)"""
        return value / self.scale_factor
    
    def inverse(self, value):
        """Transform on read (parent → user)"""
        return value * self.scale_factor

base_signal = EpicsSignal('MY:PV', name='base')
scaled = ScaledSignal(base_signal, scale_factor=10.0, name='scaled')

scaled.put(100)         # Writes 10 to MY:PV
print(scaled.get())     # Reads MY:PV value * 10
```

**Must implement:**
- `forward(value)` - Transform user value before writing to parent
- `inverse(value)` - Transform parent value before returning to user

### InternalSignal - Non-EPICS Signal

Signal not backed by EPICS PV:

```python
from ophyd.signal import InternalSignal

class MyDevice(Device):
    readback = Cpt(EpicsSignalRO, '.RBV')
    computed = Cpt(InternalSignal, kind='normal')
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        
        def update_computed(**kwargs):
            rbv = self.readback.get()
            self.computed.put(rbv * 2.0)
        
        self.readback.subscribe(update_computed)
```

### AttributeSignal - Python Attribute as Signal

Wraps a Python object attribute as a Signal:

```python
from ophyd.signal import AttributeSignal

class MyClass:
    def __init__(self):
        self.value = 42

obj = MyClass()
sig = AttributeSignal(attr='value', parent=obj, name='sig')
print(sig.get())  # 42
sig.put(100)
print(obj.value)  # 100
```

## Status Objects

Status objects track async operations (moves, acquisitions, etc.) and notify when complete. All positioner `set()` methods must return a Status.

### DeviceStatus - Basic Status

```python
from ophyd import Status, DeviceStatus

def my_set(self, value):
    status = DeviceStatus(self, timeout=10.0, settle_time=0.5)
    
    def done_callback(**kwargs):
        status.set_finished()  # Mark success
    
    self.done_pv.subscribe(done_callback, run=False)
    self.setpoint_pv.put(value)
    
    return status
```

**Completion methods:**
- `status.set_finished()` - Mark as succeeded
- `status.set_exception(exc)` - Mark as failed with exception

**Waiting:**
```python
status = device.set(10.0)
status.wait()           # Block until complete
status.wait(timeout=5)  # Block max 5 seconds
```

**Callbacks:**
```python
def callback(status):
    error = status.exception()
    if error is None:
        print("Success")
    else:
        print(f"Failed: {error}")

status.add_callback(callback)
```

**Properties:**
- `status.done` - True if complete
- `status.success` - True if succeeded
- `status.timeout` - Timeout in seconds
- `status.settle_time` - Extra delay after done

### SubscriptionStatus - Event-Based Completion

Status that completes based on a signal's subscription. Cleaner than manual subscribe/unsubscribe:

```python
from ophyd import SubscriptionStatus

def trigger(self):
    """Trigger detector acquisition"""
    
    def check_done(value, old_value, **kwargs):
        """Return True when acquisition complete"""
        return (old_value == 1 and value == 0)
    
    status = SubscriptionStatus(self.acquire_signal, check_done, run=False)
    self.acquire_signal.put(1)
    return status
```

**Parameters:**
```python
SubscriptionStatus(
    signal,              # Signal to subscribe to
    callback,           # Function returning True when done
    event_type=None,    # Event type (default: signal.SUB_VALUE)
    timeout=None,       # Timeout in seconds
    settle_time=0,      # Extra delay after done
    run=True           # If True, start subscribed immediately
)
```

**Callback signature:**
```python
def callback(value, old_value, **kwargs) -> bool:
    """Return True if done, False otherwise"""
```

### StableSubscriptionStatus - Stability-Based Completion

Status that completes when condition remains true for a duration:

```python
from ophyd import StableSubscriptionStatus

def set(self, setpoint):
    """Set temperature and wait for stability"""
    
    def check_stable(value, **kwargs):
        """Return True when in range"""
        return abs(value - setpoint) < 0.1
    
    status = StableSubscriptionStatus(
        self.readback,
        check_stable,
        stability_time=2.0,  # Must be stable for 2 seconds
        timeout=60.0
    )
    self.setpoint.put(setpoint)
    return status
```

Stability timer starts when callback first returns True, resets if callback returns False, succeeds if callback stays True for `stability_time` seconds.

### MoveStatus - Positioner Status with Progress

Returned by positioner moves. Supports progress updates via `watch()`:

```python
status = motor.set(100)

def progress_callback(*, name, current, target, **kwargs):
    print(f"{name}: {current}/{target}")

status.watch(progress_callback)
status.wait()
```

## Bluesky Integration Surface

Ophyd devices expose standard methods called by Bluesky RunEngine:

### read() and describe()

```python
# Called during data acquisition
reading = device.read()
# Returns: {'device_component': {'value': 10.0, 'timestamp': 1234567890.0}}

description = device.describe()
# Returns: {'device_component': {'source': 'PV:NAME', 'dtype': 'number', 'shape': []}}
```

Components with `kind=Kind.normal` or `kind=Kind.hinted` are included.

### read_configuration() and describe_configuration()

```python
# Called once at scan start
config = device.read_configuration()
config_desc = device.describe_configuration()
```

Components with `kind=Kind.config` are included.

### trigger()

For detector-like devices. Should start acquisition and return Status:

```python
class MyDetector(Device):
    acquire = Cpt(EpicsSignal, 'Acquire')
    
    def trigger(self):
        status = Status(self, timeout=10)
        
        def done_callback(value, old_value, **kwargs):
            if old_value == 1 and value == 0:
                status.set_finished()
        
        self.acquire.subscribe(done_callback)
        self.acquire.put(1)
        return status
```

### stage() and unstage()

Setup/cleanup before/after scans. Use `stage_sigs` for common case of setting signals:

```python
class MyDetector(Device):
    num_images = Cpt(EpicsSignal, 'NumImages')
    trigger_mode = Cpt(EpicsSignal, 'TriggerMode')
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.stage_sigs[self.num_images] = 100
        self.stage_sigs[self.trigger_mode] = 'External'
```

On `stage()`: signals set to specified values, original values cached.
On `unstage()`: signals restored to original values.

Custom staging:
```python
class MyDevice(Device):
    def stage(self):
        print("Custom staging")
        super().stage()  # MUST call super
        return [self]    # Return list of self
    
    def unstage(self):
        print("Custom unstaging")
        super().unstage()  # MUST call super
        return [self]
```

### set() for Settable Devices

For devices that can be "set" to a value (positioners, etc.):

```python
status = device.set(value, timeout=10)
status.wait()
```

Must return Status object.

## Common Patterns and Pitfalls

### Pattern: Multiple Inheritance Order

Always `Device` before `PositionerBase`:

```python
class MyMotor(Device, PositionerBase):  # Correct
    pass

class MyMotor(PositionerBase, Device):  # WRONG
    pass
```

### Pitfall: Instantiating Base Classes

`PVPositioner` and `PVPositionerPC` cannot be instantiated directly:

```python
pos = PVPositioner('PREFIX')  # TypeError
```

Must subclass and define components.

### Pitfall: Forgetting super() in Overrides

```python
class MyDevice(Device):
    def stage(self):
        self.do_something()
        super().stage()  # REQUIRED
```

### Pitfall: Not Returning Status from set()

```python
def set(self, value):
    self.signal.put(value)
    # WRONG: Must return Status object
    
def set(self, value):
    status = Status(self)
    self.signal.put(value)
    status.set_finished()
    return status  # Correct
```

### Pattern: Prefix vs Full PV Names

For devices where components use different prefixes:

```python
class MultiPrefixDevice(Device):
    signal1 = Cpt(EpicsSignal, 'SYS1:SIGNAL')
    signal2 = Cpt(EpicsSignal, 'SYS2:SIGNAL')

# Instantiate with empty prefix
dev = MultiPrefixDevice('', name='dev')
```

Or use `add_prefix=()` to disable prefix addition:

```python
class MultiPrefixDevice(Device):
    signal1 = Cpt(EpicsSignal, 'SYS1:SIGNAL', add_prefix=())
    signal2 = Cpt(EpicsSignal, 'PREFIX:', add_prefix=('suffix',))
```

### Pattern: wait_for_connection()

Always wait for connection before using device:

```python
device = MyDevice('PREFIX:', name='device')
device.wait_for_connection(timeout=5)
# Now safe to use device
```

### Pattern: Subscription to Component Changes

```python
def callback(value, old_value, timestamp, **kwargs):
    print(f"Value changed: {old_value} → {value} at {timestamp}")

device.component.subscribe(callback)
device.component.subscribe(callback, event_type=device.component.SUB_VALUE)
```

### Pattern: Setting Limits

For `PVPositioner` and `SoftPositioner`:

```python
class MyPositioner(PVPositioner):
    setpoint = Cpt(EpicsSignal, '.VAL')
    readback = Cpt(EpicsSignalRO, '.RBV')
    done = Cpt(EpicsSignalRO, '.DMOV')
    done_value = 1

pos = MyPositioner('PREFIX', name='pos', limits=(-10, 10))

# Or set after creation
pos._limits = (-10, 10)
```

For `EpicsMotor`, limits come from PV metadata (.LLM/.HLM):

```python
motor = EpicsMotor('PREFIX', name='motor')
print(motor.limits)  # From PV
```

### Pattern: Custom EGU (Engineering Units)

```python
class MyPositioner(PVPositioner):
    setpoint = Cpt(EpicsSignal, '.VAL')
    readback = Cpt(EpicsSignalRO, '.RBV')
    done = Cpt(EpicsSignalRO, '.DMOV')
    done_value = 1

pos = MyPositioner('PREFIX', name='pos', egu='mm')
print(pos.egu)  # 'mm'
```

For `EpicsMotor`, EGU comes from .EGU field:

```python
motor = EpicsMotor('PREFIX', name='motor')
print(motor.egu)  # From motor.motor_egu PV
```

## Complete Examples

### Example: Temperature Controller with Ramping

```python
from ophyd import PVPositioner, Component as Cpt, EpicsSignal, EpicsSignalRO

class LakeShore336(PVPositioner):
    """LakeShore 336 temperature controller"""
    
    setpoint = Cpt(EpicsSignal, 'SP', kind='normal')
    readback = Cpt(EpicsSignalRO, 'T', kind='hinted')
    heater_range = Cpt(EpicsSignal, 'Range', kind='config')
    ramp_rate = Cpt(EpicsSignal, 'RampR', kind='config')
    ramp_enable = Cpt(EpicsSignal, 'RampEn', kind='config')
    
    done_value = 0
    
    def __init__(self, prefix, **kwargs):
        super().__init__(prefix, **kwargs)
        self.stage_sigs[self.ramp_enable] = 1

ls336 = LakeShore336('LS336:1:', name='ls336', egu='K', timeout=600)
ls336.wait_for_connection()
ls336.move(300.0, wait=True)
```

### Example: Slit System with Virtual Center/Gap

```python
from ophyd.pseudopos import PseudoPositioner, PseudoSingle
from ophyd.pseudopos import pseudo_position_argument, real_position_argument
from ophyd import Component as Cpt, EpicsMotor

class Slits(PseudoPositioner):
    """4-blade slit with center/gap virtual axes"""
    
    # Pseudo axes
    x_center = Cpt(PseudoSingle, limits=(-10, 10), egu='mm')
    x_gap = Cpt(PseudoSingle, limits=(0, 20), egu='mm')
    y_center = Cpt(PseudoSingle, limits=(-10, 10), egu='mm')
    y_gap = Cpt(PseudoSingle, limits=(0, 20), egu='mm')
    
    # Real motors
    x_inboard = Cpt(EpicsMotor, 'XIn}Mtr')
    x_outboard = Cpt(EpicsMotor, 'XOut}Mtr')
    y_top = Cpt(EpicsMotor, 'YTop}Mtr')
    y_bottom = Cpt(EpicsMotor, 'YBot}Mtr')
    
    @pseudo_position_argument
    def forward(self, pseudo_pos):
        """center, gap → blade positions"""
        xc = pseudo_pos.x_center
        xg = pseudo_pos.x_gap
        yc = pseudo_pos.y_center
        yg = pseudo_pos.y_gap
        
        return self.RealPosition(
            x_inboard=xc - xg/2,
            x_outboard=xc + xg/2,
            y_bottom=yc - yg/2,
            y_top=yc + yg/2
        )
    
    @real_position_argument
    def inverse(self, real_pos):
        """blade positions → center, gap"""
        x_in = real_pos.x_inboard
        x_out = real_pos.x_outboard
        y_bot = real_pos.y_bottom
        y_top = real_pos.y_top
        
        return self.PseudoPosition(
            x_center=(x_in + x_out) / 2,
            x_gap=x_out - x_in,
            y_center=(y_bot + y_top) / 2,
            y_gap=y_top - y_bot
        )

slits = Slits('SLITS:', name='slits')
slits.wait_for_connection()

# Move in virtual coordinates
slits.move(x_center=0, x_gap=1.0, y_center=0, y_gap=1.0, wait=True)

# Or move individual pseudo axes
slits.x_gap.move(2.0, wait=True)
```

### Example: Multi-Channel Analyzer

```python
from ophyd import Device, Component as Cpt, EpicsSignal, EpicsSignalRO
from ophyd.device import DynamicDeviceComponent as DDCpt, Kind

class MCA(Device):
    """Multi-channel analyzer with dynamic channels"""
    
    num_channels = Cpt(EpicsSignal, 'NuseAll', kind='config')
    start_acquire = Cpt(EpicsSignal, 'EraseStart')
    acquiring = Cpt(EpicsSignalRO, 'Acquiring')
    elapsed_real = Cpt(EpicsSignalRO, 'ElapsedReal', kind='normal')
    
    @DDCpt
    def channels(self):
        """Dynamically create channel components"""
        num_ch = int(self.num_channels.get())
        return {f'ch{i:02d}': (EpicsSignalRO, f'mca{i}', {'kind': Kind.omitted})
                for i in range(num_ch)}
    
    def trigger(self):
        from ophyd import SubscriptionStatus
        
        def check_done(value, old_value, **kwargs):
            return (old_value == 1 and value == 0)
        
        status = SubscriptionStatus(self.acquiring, check_done, run=False)
        self.start_acquire.put(1)
        return status

mca = MCA('MCA:1:', name='mca')
mca.wait_for_connection()
# Access dynamic channels: mca.channels.ch00, mca.channels.ch01, ...
```

### Example: Custom Motor with Backlash Correction

```python
from ophyd import Device, Component as Cpt, EpicsSignal, EpicsSignalRO
from ophyd.positioner import PositionerBase
from ophyd import Status

class BacklashMotor(Device, PositionerBase):
    """Motor with software backlash correction"""
    
    user_readback = Cpt(EpicsSignalRO, '.RBV', kind='hinted')
    user_setpoint = Cpt(EpicsSignal, '.VAL')
    done_move = Cpt(EpicsSignalRO, '.DMOV')
    velocity = Cpt(EpicsSignal, '.VELO', kind='config')
    
    backlash_distance = 0.1  # mm
    
    @property
    def position(self):
        return self.user_readback.get()
    
    def set(self, value, *, timeout=None, **kwargs):
        current = self.position
        
        if value < current:
            # Moving negative: overshoot then return
            overshoot = value - self.backlash_distance
            self.user_setpoint.put(overshoot, wait=True)
        
        # Final move to target
        status = Status(self, timeout=timeout)
        
        def done_callback(value, **kwargs):
            if value == 1:
                status.set_finished()
        
        self.done_move.subscribe(done_callback, run=False)
        self.user_setpoint.put(value)
        
        return status
    
    def stop(self, *, success=False):
        self.user_setpoint.put(self.position)
        super().stop(success=success)

motor = BacklashMotor('IOC:m1', name='motor', timeout=30)
motor.backlash_distance = 0.2
motor.move(10.0, wait=True)
```

### Example: Detector with External Trigger

```python
from ophyd import Device, Component as Cpt, EpicsSignal, EpicsSignalRO
from ophyd import SubscriptionStatus

class TriggeredDetector(Device):
    """Detector with external trigger support"""
    
    image_counter = Cpt(EpicsSignalRO, 'ArrayCounter_RBV', kind='normal')
    trigger_mode = Cpt(EpicsSignal, 'TriggerMode', kind='config')
    num_images = Cpt(EpicsSignal, 'NumImages', kind='config')
    acquire = Cpt(EpicsSignal, 'Acquire')
    acquiring = Cpt(EpicsSignalRO, 'Acquire_RBV')
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.stage_sigs[self.trigger_mode] = 'External'
        self.stage_sigs[self.num_images] = 1
    
    def trigger(self):
        """Software trigger for single image"""
        initial_counter = self.image_counter.get()
        target_counter = initial_counter + 1
        
        def check_done(value, **kwargs):
            return value >= target_counter
        
        status = SubscriptionStatus(self.image_counter, check_done, run=False)
        self.acquire.put(1)
        return status

det = TriggeredDetector('DET:1:', name='det')
det.wait_for_connection()

# Use in scan
from bluesky.plans import count
from bluesky import RunEngine
RE = RunEngine()
RE(count([det], num=10))
```

## Testing and Debugging

### Connection Testing

```python
device = MyDevice('PREFIX:', name='device')

# Check if connected
print(device.connected)

# Wait with timeout
try:
    device.wait_for_connection(timeout=5.0)
except TimeoutError:
    print("Connection failed")
```

### Component Inspection

```python
# List all components
for attr, cpt in device.component_names.items():
    print(f"{attr}: {cpt}")

# Walk component hierarchy
from ophyd.device import walk_components
for ancestors, dotted_name, cpt in walk_components(device):
    print(f"{dotted_name}: {cpt.cls}")
```

### Reading Values Directly

```python
# Get without triggering monitors
value = signal.get(use_monitor=False)

# Put without waiting
signal.put(value, wait=False)

# Put with completion callback
def done_callback(**kwargs):
    print("Put complete")

signal.put(value, callback=done_callback)
```

### Status Debugging

```python
status = device.set(10.0)

# Check status
print(status.done)     # Boolean
print(status.success)  # Boolean
print(status.timeout)  # Seconds

# Get exception without raising
exc = status.exception(timeout=1.0)
if exc:
    print(f"Failed: {exc}")
```

## Summary Checklist

**Creating a Device:**
- [ ] Subclass `Device`
- [ ] Define components with `Cpt(SignalClass, 'suffix', kind=...)`
- [ ] Instantiate with `prefix` and `name`
- [ ] Call `wait_for_connection()`

**Creating a PVPositioner:**
- [ ] Subclass `PVPositioner` (or variant)
- [ ] Define `setpoint` component
- [ ] Define `readback` component (optional but recommended)
- [ ] Define `done` signal OR use `PVPositionerPC`
- [ ] Set `done_value` attribute if using `done` signal
- [ ] Define `stop_signal` (optional)
- [ ] Set `stop_value` if using `stop_signal`

**Creating a PseudoPositioner:**
- [ ] Subclass `PseudoPositioner`
- [ ] Define pseudo axes with `Cpt(PseudoSingle, ...)`
- [ ] Define real axes with `Cpt(Motor/Positioner, ...)`
- [ ] Implement `forward(pseudo_pos)` with `@pseudo_position_argument`
- [ ] Implement `inverse(real_pos)` with `@real_position_argument`
- [ ] Return `self.RealPosition(...)` from `forward()`
- [ ] Return `self.PseudoPosition(...)` from `inverse()`

**Creating Custom Positioner:**
- [ ] Subclass `Device, PositionerBase` (in that order)
- [ ] Implement `position` property
- [ ] Implement `set(value, *, timeout=None, **kwargs)` returning Status
- [ ] Implement `stop(*, success=False)`

**Implementing trigger():**
- [ ] Create and return Status object
- [ ] Start acquisition/action
- [ ] Mark status finished when complete

**Overriding stage()/unstage():**
- [ ] Call `super().stage()` / `super().unstage()`
- [ ] Return `[self]`

**Status objects:**
- [ ] Always return Status from `set()` and `trigger()`
- [ ] Call `status.set_finished()` on success
- [ ] Call `status.set_exception(exc)` on failure
- [ ] Set reasonable `timeout` parameter
