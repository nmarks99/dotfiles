---
name: ur-rtde
description: Build, debug, and review C++ robot-control applications using ur_rtde, including RTDEControlInterface, RTDEReceiveInterface, RTDEIOInterface, DashboardClient, RobotiqGripper, realtime loops, motion, force mode, contact detection, controller setup, and CMake integration. Use when working with Universal Robots through this repository or the installed ur_rtde C++ library.
---

# ur_rtde C++

Use this skill for C++ applications that control or monitor Universal Robots with ur_rtde. Prefer the public headers and current implementation over copied snippets or prose documentation when they disagree.

## Start With Safety And Context

Before generating code that can move a robot or energize outputs, establish:

- Whether the target is URSim or physical hardware.
- Robot model, PolyScope version, and controller generation.
- Robot hostname/IP and whether the controller is in remote-control mode.
- Default uploaded-script, ExternalControl URCap, or custom-script operation.
- Control frequency and, for streamed control, timing and watchdog policy.
- TCP, payload, center of gravity, workspace, joint limits, fixtures, and collision assumptions.
- Required final state for motion modes, scripts, digital outputs, analog outputs, and grippers.

Do not invent executable poses, joint vectors, forces, torques, speeds, accelerations, blends, payloads, or I/O states for physical hardware. Ask for them or use clearly marked placeholders. Recommend URSim and reduced speed for initial validation. `isPoseWithinSafetyLimits()` and `isJointsWithinSafetyLimits()` help with controller safety limits, but they do not perform environment collision checking.

Never imply that software cleanup replaces the robot safety system, risk assessment, emergency stop, protective stops, safety-rated I/O, or guarded workcell controls.

## Source Of Truth

Inspect these files when exact signatures or version behavior matter:

- `include/ur_rtde/rtde_control_interface.h`
- `include/ur_rtde/rtde_receive_interface.h`
- `include/ur_rtde/rtde_io_interface.h`
- `include/ur_rtde/dashboard_client.h`
- `include/ur_rtde/robotiq_gripper.h`
- `src/rtde_control_interface.cpp`
- `src/rtde_receive_interface.cpp`
- `src/rtde_io_interface.cpp`
- `examples/cpp/`
- `doc/examples/examples.rst`
- `doc/guides/guides.rst`

The installed library may differ from this checkout. When helping an external consumer, verify the installed ur_rtde version and its headers before relying on recently added methods.

## Choose The Interface

Use the narrowest interface that matches the job:

| Interface | Purpose | Connection behavior |
| --- | --- | --- |
| `RTDEControlInterface` | Motion, servo/speed/force/torque modes, kinematics, control script | Connects during construction; RTDE port 30004 and normally URScript port 30003 |
| `RTDEReceiveInterface` | Robot telemetry, status, I/O feedback, CSV recording | Connects and starts its receive thread during construction; RTDE port 30004 |
| `RTDEIOInterface` | Digital/analog outputs, speed slider, RTDE input registers | Connects during construction; independent RTDE connection on port 30004 |
| `DashboardClient` | Power, brakes, program loading/play/stop, safety queries | Construct, then explicitly call `connect()`; port 29999 |
| `RobotiqGripper` | Robotiq URCap socket protocol | Construct, then explicitly call `connect()`; default port 63352 |

Control, receive, and I/O are separate connections. Their observations are not atomically synchronized. Do not treat a receive sample as immediate proof that a just-issued control or I/O command took effect.

`RTDEControlInterface` is not thread-safe. Serialize access if multiple application threads can call it. Prefer one owner/control thread.

## Build And Link

Use the exported CMake target:

```cmake
cmake_minimum_required(VERSION 3.11)
project(robot_app LANGUAGES CXX)

find_package(ur_rtde REQUIRED)

add_executable(robot_app main.cpp)
target_link_libraries(robot_app PRIVATE ur_rtde::rtde)
```

Include only the interfaces used:

```cpp
#include <ur_rtde/rtde_control_interface.h>
#include <ur_rtde/rtde_receive_interface.h>
#include <ur_rtde/rtde_io_interface.h>
#include <ur_rtde/dashboard_client.h>
#include <ur_rtde/robotiq_gripper.h>
```

For a nonstandard installation, set `CMAKE_PREFIX_PATH` to the installation prefix or `ur_rtde_DIR` to the directory containing `ur_rtdeConfig.cmake`, commonly `<prefix>/lib/cmake/ur_rtde`.

For a C++-only source build, configure with `-DPYTHON_BINDINGS=OFF`. Do not run a project build unless the user asks and local instructions permit it.

## Controller Connection Modes

### Default Uploaded Script

The default control constructor uploads and runs ur_rtde's control URScript:

```cpp
ur_rtde::RTDEControlInterface control(robot_ip);
```

The default frequency is 500 Hz on e-Series/UR-Series and 125 Hz on CB-series. Applicable physical controllers must be in remote-control mode. The robot must be powered, brakes released, and free of unresolved safety faults.

### ExternalControl URCap

Use the frequency argument before flags and the URCap port after flags:

```cpp
const double frequency = 500.0;
const uint16_t flags =
    ur_rtde::RTDEControlInterface::FLAG_USE_EXT_UR_CAP |
    ur_rtde::RTDEControlInterface::FLAG_VERBOSE;

ur_rtde::RTDEControlInterface control(
    robot_ip, frequency, flags, 50002);
```

The robot program must contain an ExternalControl node configured with the host computer's IP. The robot connects back to the host's script server, so the host port must be reachable. Construction normally waits for Play. `FLAG_NO_WAIT` skips that wait, but commands must not be issued until the controller program is running. This mode is rejected by the current implementation on Windows and macOS.

### Custom Script

Pass flags as the third constructor argument, not the second:

```cpp
ur_rtde::RTDEControlInterface control(
    robot_ip,
    -1.0,
    ur_rtde::RTDEControlInterface::FLAG_CUSTOM_SCRIPT);
```

The matching script must already be part of the controller program. Keep its register offset consistent with the client and remove source-template version tags when preparing a controller-side script.

### Useful Flags

- `FLAG_UPLOAD_SCRIPT`: default uploaded-script behavior.
- `FLAG_USE_EXT_UR_CAP`: use ExternalControl.
- `FLAG_VERBOSE`: diagnostic output.
- `FLAG_UPPER_RANGE_REGISTERS`: use external-client RTDE register range.
- `FLAG_NO_WAIT`: initialize without waiting for the controller program.
- `FLAG_CUSTOM_SCRIPT`: use a manually installed controller script.
- `FLAG_NO_EXT_FT`: disable external force-torque sensor support.
- `FLAG_DISABLE_REMOTE_CONTROL_CHECK`: bypass the remote-mode check only when the deployment explicitly requires it.

Combine flags with bitwise OR.

## Motion And Units

UR vectors normally contain six values:

- Joint position `q`: radians.
- Joint speed `qd`: radians/second.
- TCP pose: `[x, y, z, rx, ry, rz]`, meters and rotation-vector radians.
- TCP speed or wrench direction: six Cartesian components.
- Wrench: forces in newtons and torques in newton-meters.

Confirm the exact public-header documentation for less common operations and version-specific methods.

Use:

- `moveJ()` for joint-space point-to-point motion.
- `moveL()` for Cartesian linear motion.
- `moveJ_IK()` or `moveL_FK()` only when their transformation semantics are intended.
- `movePath()` with `Path` and `PathEntry` for typed paths.
- Path rows as six target values followed by velocity, acceleration, and blend when using vector path overloads.
- Zero blend at the final waypoint unless a subsequent segment is deliberately expected.

Blocking motion is the default. Check the returned `bool`. For interruptible motion, set `asynchronous = true`, monitor `getAsyncOperationProgressEx()`, enforce an application timeout, and stop with the matching `stopJ()` or `stopL()`.

Do not use fixed sleeps as evidence that an asynchronous operation started or remains active. Prefer the extended async status over legacy `getAsyncOperationProgress()`, whose negative completion values alternate between operations.

## Streamed Control

Pair `initPeriod()` and `waitPeriod()` on every cycle. Pass a command period consistent with the interface frequency.

```cpp
const double frequency = 500.0;
const double dt = 1.0 / frequency;
ur_rtde::RTDEControlInterface control(robot_ip, frequency);

bool servo_active = false;
try
{
    if (!control.setWatchdog(10.0))
    {
        throw std::runtime_error("failed to configure watchdog");
    }

    servo_active = true;
    while (keep_running)
    {
        const auto cycle_start = control.initPeriod();
        const std::vector<double> target = next_validated_target();
        if (!control.servoJ(target, 0.0, 0.0, dt, 0.1, 300.0))
        {
            throw std::runtime_error("servoJ failed");
        }
        if (!control.kickWatchdog())
        {
            throw std::runtime_error("watchdog update failed");
        }
        control.waitPeriod(cycle_start);
    }
}
catch (...)
{
    if (servo_active)
    {
        try { control.servoStop(); } catch (...) {}
    }
    try { control.stopScript(); } catch (...) {}
    throw;
}

if (servo_active)
{
    control.servoStop();
}
control.stopScript();
```

Adapt cleanup to the active mode:

| Active operation | Terminate with |
| --- | --- |
| `servoJ()`, `servoL()`, `servoC()` | `servoStop()` |
| `speedJ()`, `speedL()` | `speedStop()` |
| `forceMode()` | `forceModeStop()` |
| `jogStart()` | `jogStop()` |
| `teachMode()` | `endTeachMode()` |
| `freedriveMode()` | `endFreedriveMode()` |
| Async joint motion | `stopJ()` |
| Async linear motion | `stopL()` |
| Contact monitor | `stopContactDetection()` and stop active motion if needed |

Call `stopScript()` after exiting the active mode when the application owns the control script. Destruction disconnects sockets but is not a guaranteed motion-mode stop. Use exception-safe cleanup. Do not hide stop failures in production code; record or escalate them according to the application's safety design.

`directTorque()` must be updated every robot timestep or the controller returns to position control. Torque and newer dynamics APIs require supported PolyScope versions. Treat torque control as a separate safety-critical design, not a minor variation of position control.

For low jitter, use a PREEMPT_RT system and appropriate scheduling privileges where required. Handle failure to acquire realtime priority and define an overrun policy. Avoid allocation, logging, blocking I/O, and unrelated work in the high-rate loop.

## Force And Contact

Before force mode:

- Configure and verify TCP and payload/CoG.
- Zero the force-torque sensor when appropriate.
- Define the task frame and selection vector deliberately.
- Understand that limits mean maximum speed on compliant axes and maximum deviation on noncompliant axes.
- Choose conservative wrench, damping, gain scaling, and limits from a validated robot-specific procedure.

Reissue `forceMode()` at the control rate and always end with `forceModeStop()`.

For supervised contact motion, prefer bounded asynchronous motion:

1. Validate a limited target and speed.
2. Start the asynchronous move.
3. Start contact detection immediately afterward.
4. Poll contact and `getAsyncOperationProgressEx()` at a suitable rate.
5. Stop on contact, completed motion, timeout, disconnect, or application cancellation.
6. Call `stopContactDetection()` and the matching motion stop when still active.

Do not issue another asynchronous move while contact detection is active. Do not copy `moveUntilContact()` into a physical-robot application without a bounded travel envelope and independent abort strategy.

## Receive And Recording

Construct with the default recipe when broad telemetry is needed:

```cpp
ur_rtde::RTDEReceiveInterface receive(robot_ip);
const std::vector<double> q = receive.getActualQ();
const std::vector<double> tcp = receive.getActualTCPPose();
```

For a reduced recipe, pass exact RTDE variable names. A getter for a variable omitted from the recipe throws at runtime. Available variables depend on controller software.

```cpp
const std::vector<std::string> variables = {
    "timestamp",
    "actual_q",
    "actual_TCP_pose"
};
ur_rtde::RTDEReceiveInterface receive(robot_ip, frequency, variables);
```

Check `startFileRecording()` and guarantee `stopFileRecording()` on every exit path. The recorder has its own thread; a foreground loop count is not necessarily the number of CSV rows.

## I/O And Registers

Use `RTDEIOInterface` for writes and `RTDEReceiveInterface` for feedback:

- Standard digital output write IDs: 0 through 7.
- Configurable digital output write IDs: 0 through 7.
- Tool digital output write IDs: 0 through 1.
- Receive-side global output bits: standard 0 through 7, configurable 8 through 15, tool 16 through 17.
- Speed slider and analog output arguments are ratios in `[0, 1]`.
- Analog values are ratios of the configured span, not volts or amperes.

Validate IDs and ratios in application code. The current implementation does not consistently enforce every documented range. Restore outputs on shutdown when the application should leave hardware de-energized.

Keep register-range configuration consistent across control, receive, I/O, and controller scripts:

- Lower range: register offset 0, reserved broadly for FieldBus/PLC use.
- Upper range: register offset 24, intended for external clients.
- Control uses `FLAG_UPPER_RANGE_REGISTERS`.
- Receive and I/O use their `use_upper_range_registers` constructor argument.

For this revision, IO setters accept input integer/double registers 18 through 22 in lower mode or 42 through 46 in upper mode. Receive's implemented default output getters cover 12 through 19 in lower mode or 36 through 43 in upper mode, despite conflicting header prose. Check recipes and implementation before changing register use. Some newer dynamics functions consume both ranges.

## Dashboard

Dashboard construction does not connect:

```cpp
ur_rtde::DashboardClient dashboard(robot_ip);
dashboard.connect();
```

Use it for controller-level operations such as power, brake release, loading and running programs, and status queries. Many commands throw when the dashboard response indicates failure. Do not automatically unlock protective stops or call `restartSafety()` without application-specific authorization and a safety-state review. `restartSafety()` can leave the robot powered off.

## Robotiq Gripper

Construction also requires an explicit connection:

```cpp
ur_rtde::RobotiqGripper gripper(robot_ip);
gripper.connect();
if (!gripper.isActive())
{
    gripper.activate(false);
}
gripper.setUnit(ur_rtde::RobotiqGripper::POSITION,
                ur_rtde::RobotiqGripper::UNIT_NORMALIZED);
```

Unit semantics are important:

- In device units, approximately 0 is open and 255 is closed.
- In normalized or percent units, 0 is closed and the maximum is open.
- Millimeter mode requires the correct physical opening range.

`START_MOVE` returns after starting. `WAIT_FINISHED` blocks until destination or object detection. Blocking gripper operations and polling loops have no application-level operation timeout, so wrap them in a bounded supervisory design when hangs matter. Interpret move returns as `eObjectStatus`. Use `emergencyRelease()` only to disengage after an emergency stop, never as routine activation.

## Errors And Recovery

Expect a mix of return values and exceptions:

- Check `bool` command results. `false` can indicate stopped script, controller not ready, safety stop, timeout, or failed transmission.
- Invalid numeric motion parameters may throw `std::invalid_argument` or `std::range_error`.
- Missing receive variables, unsupported controller features, and state/calculation failures may throw `std::runtime_error`.
- Startup state errors may throw `std::logic_error`.
- Dashboard socket failures may surface Boost system exceptions.
- Robotiq emergency-stop responses may throw `GripperStateException`.

On connection loss, some command paths reconnect and retry internally. Do not assume the active robot mode, async operation, or application state survived. Re-establish state explicitly before resuming. Use `isConnected()`, controller status, receive safety status, and application state together rather than treating one boolean as complete recovery proof.

## Example Map

Use examples to discover APIs, then correct their lifecycle and safety limitations:

| Example | Demonstrates | Important caveat |
| --- | --- | --- |
| `servoj_example.cpp` | 2 ms joint servo loop | Add watchdog, validated trajectory, return checks, and exception-safe `servoStop()` |
| `speedj_example.cpp` | Joint-speed streaming | Add watchdog, overrun policy, and exception-safe `speedStop()` |
| `realtime_control_example.cpp` | Realtime priorities, receive feedback, `servoL()` | ExternalControl-specific, fixed 500 Hz, no exception-path stop |
| `forcemode_example.cpp` | Repeated force-mode updates | Values are not generally safe; add payload/TCP setup and guaranteed stop |
| `jog_example.cpp` | Tool-frame keyboard jogging | It reads keyboard input twice per loop and lacks robust cleanup |
| `move_async_example.cpp` | Async `moveJ()`/`moveL()` and interruption | Fixed sleeps do not establish async state |
| `move_path_async_example.cpp` | Typed `Path` and progress | Prefer extended async status and bounded polling |
| `contact_detection_example.cpp` | Async move plus contact monitor | Polling is coarse and startup/cleanup handling is incomplete |
| `move_until_contact.cpp` | Blocking contact move | Unbounded context-dependent downward motion; do not copy blindly |
| `movej_path_with_blend_example.cpp` | Vector path and blends | Despite its name, it calls `moveL()` |
| `io_example.cpp` | IO writes and receive-side readback | Leaves outputs energized and assumes 10 ms is enough for feedback |
| `record_data_example.cpp` | CSV recording and receive timing | Its loop count is not recorder row count; cleanup is not exception-safe |
| `robotiq_gripper_example.cpp` | Units, sync/async moves, status | Misuses emergency release for an inactive gripper and has unbounded polling |

The standalone `examples/cpp/CMakeLists.txt` does not include every C++ example. The top-level `CMakeLists.txt` builds additional examples and supplies dependencies such as Boost.Program_options and Curses.

## Review Checklist

When writing or reviewing ur_rtde C++ code, verify:

- Correct interface and constructor argument order.
- Correct controller mode, ports, platform, and PolyScope feature support.
- No hard-coded physical-robot address or executable pose unless explicitly required.
- Units and vector lengths are clear.
- TCP, payload, limits, and environment assumptions are established.
- Every command result is handled.
- Every blocking or polling operation has an appropriate timeout/cancellation policy.
- Async operations use extended status and the matching stop command.
- Stream loops pair `initPeriod()` with `waitPeriod()` and have watchdog/overrun handling.
- Active modes terminate on success, exceptions, signals, and shutdown.
- `stopScript()` follows mode-specific cleanup when the application owns the script.
- I/O final states are deliberate.
- Register ranges match across all clients and controller scripts.
- Calls to one `RTDEControlInterface` are serialized.
- Separate control and receive connections are not assumed to be atomic.
- Code includes its direct standard-library dependencies and does not rely on transitive includes.
