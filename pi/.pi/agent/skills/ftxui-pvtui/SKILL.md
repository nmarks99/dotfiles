---
name: ftxui-pvtui
description: Write EPICS-aware C++ terminal UI applications with PVTUI v0.4 (FTXUI v7 + pace CA/PVA client) -- pvtui::App, ArgParser, PV widgets (InputWidget, ButtonWidget, Monitor, ChoiceWidget, BitsWidget, SliderWidget), EPICSColor, pace::Context, FTXUI elements/components/event loops, and CMake setup. Use for pvtui apps, pvtui library changes, or plain FTXUI TUIs.
---

# PVTUI v0.4 + FTXUI v7

PVTUI is a C++17 static library for building terminal UIs that read and write EPICS PVs.
- It wraps FTXUI v7.0.0 components.
- It connects to PVs through the header-only **pace** library: CA through EPICS Base, PVA through PVXS.
- Repo: https://github.com/BCDA-APS/pvtui

Reference files (read when needed):
- `references/ftxui-dom.md`: FTXUI elements, decorators, layout, canvas, table, colors.
- `references/ftxui-component.md`: FTXUI components, options structs, containers, events, the main loop, animation.
- `references/pace.md`: pace API (`Context`, `ChannelBase`, `Enum`, type conversion, threading).

---

## 1. Architecture

```
ftxui::screen <- ftxui::dom <- ftxui::component <- pvtui (static lib) -> pace (header-only) -> ca, Com, pvxs
```

| Header | Contents |
|---|---|
| `<pvtui/pvtui.hpp>` | Includes everything below |
| `<pvtui/app.hpp>` | `pvtui::ArgParser`, `pvtui::App` |
| `<pvtui/widgets.hpp>` | `Widget` and the widget classes, `EPICSColor`, `unicode`, enums |
| `<pace/pace.hpp>` | `pace::Context`, `pace::ChannelBase`, `pace::Enum` |
| `<ftxui/ftxui.hpp>` | FTXUI umbrella header (v7). pvtui headers include it. |

Data flow:
```
IOC -> CA/PVA callback thread -> ChannelBase staged value (mutex)
    -> Context::sync() on the main thread copies it into bound variables
    -> App posts Event::Custom -> FTXUI redraws -> Renderer reads widget.value()
```
Bound variables change only in `sync()`. Renderers read them on the same thread, so they need no locking.

---

## 2. Build

Required: `EPICS_BASE`, `PVXS`, and `EPICS_HOST_ARCH`, set in the environment or with `-D`. PVXS must be built against the same EPICS Base.

### 2.1 App inside the pvtui tree

Add the target to `apps/CMakeLists.txt`, and add it to the `install(TARGETS ...)` list in the same file:
```cmake
add_executable(pvtui_myapp myapp.cpp)
target_link_libraries(pvtui_myapp PRIVATE pvtui)
```
For a multi-file app, use its own subdirectory, as `apps/motor/` does.

Presets (in `CMakePresets.json`):
```bash
cmake --preset dev        # Debug, tests and docs ON, shared EPICS. Output: build/dev/bin/
cmake --build build/dev
cmake --preset release    # Release, EPICS_STATIC=ON. Output: build/release/bin/
cmake --build build/release
cmake --install build/release --prefix <prefix>
```
Options: `FETCH_FTXUI` (ON), `BUILD_LIB` (ON), `BUILD_APPS` (ON), `BUILD_TESTS` (OFF), `BUILD_DOCS` (OFF), `EPICS_STATIC` (OFF).

### 2.2 Downstream project against an installed pvtui

```cmake
cmake_minimum_required(VERSION 3.22)
project(myapp LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
find_package(pvtui REQUIRED CONFIG)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE pvtui::pvtui)
```
```bash
cmake -B build --fresh -DCMAKE_PREFIX_PATH=<pvtui-prefix>
```
- `pvtui::pvtui` brings in the FTXUI targets, the pace headers, ca/Com and pvxs.
- Use `CMAKE_PREFIX_PATH`, not `CMAKE_INSTALL_PREFIX`.
- Use `--fresh` when you change prefixes, because `pvtui_DIR` and `ftxui_DIR` are cached.
- The installed config has absolute EPICS paths, so the EPICS installation must exist on the build host at the same path.

### 2.3 Plain FTXUI (no EPICS)

```cmake
include(FetchContent)
FetchContent_Declare(ftxui GIT_REPOSITORY https://github.com/ArthurSonzogni/ftxui GIT_TAG v7.0.0)
FetchContent_MakeAvailable(ftxui)
target_link_libraries(myapp PRIVATE ftxui::component)   # or ftxui::ftxui (umbrella)
```

---

## 3. App and ArgParser

```cpp
struct App {
    App(int argc, char* argv[], std::initializer_list<const char* const> extra_params = {});
    void run(const ftxui::Component& renderer, int poll_period_ms = 100);
    std::function<void(App&, const ftxui::Component&)> main_loop;  // replaceable
    int poll_period_ms = 100;
    pvtui::ArgParser args;
    pace::Context context;           // protocol comes from --provider (default "ca")
    ftxui::ScreenInteractive screen; // ScreenInteractive::Fullscreen()
};
```
Members are built in declaration order, so `args` is parsed before `context` is created.

`ArgParser` wraps argh:
- `help(msg)` prints `msg` and returns true if `-h` or `--help` is given.
- `flag("name")` returns a bool.
- `param("--name")` returns a string, or `""` if the parameter is not given.
- `positional_args()` returns a vector. Element `[0]` is the program name.
- `provider` holds the protocol name.
- `--provider` is always registered. Pass any other named parameters as `extra_params` (for example `{"--prefix"}`). If you do not register them, argh reads the next token as a positional argument.

The default `main_loop` (from `app.cpp`):
```cpp
ftxui::Loop loop(&app.screen, renderer);
while (!loop.HasQuitted()) {
    if (app.context.sync()) app.screen.PostEvent(ftxui::Event::Custom);
    loop.RunOnce();
    std::this_thread::sleep_for(std::chrono::milliseconds(app.poll_period_ms));
}
```

Custom loop (for example, to sample data at a fixed rate). Your loop must do all three steps:
```cpp
app.main_loop = [&](pvtui::App& app, const ftxui::Component& root) {
    ftxui::Loop loop(&app.screen, root);
    while (!loop.HasQuitted()) {
        app.context.sync();                          // 1. copy PV data
        /* update derived data */
        app.screen.PostEvent(ftxui::Event::Custom);  // 2. request a redraw
        loop.RunOnce();                              // 3. process input and draw
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
    }
};
app.run(root);
```

Quit: Ctrl-C is handled by FTXUI. For a key binding, use `CatchEvent` and call `app.screen.Exit()`.

---

## 4. Widgets

All widgets are in `namespace pvtui` and derive from `Widget`. Each one has two constructors:
- `X(pace::Context& ctxt, const std::string& pv_name, ...)`
- `X(App& app, const std::string& pv_name, ...)`, which calls the first one with `app.context`.

The constructor connects to the PV and binds a value that the widget owns through a `shared_ptr`.

### 4.1 Widget base

| Method | Returns |
|---|---|
| `pv_name()` | PV name |
| `component()` | `ftxui::Component`. Throws `std::runtime_error` if no component is set. |
| `connected()` | Connection state |
| `value_as_string()` | String form of the value. Works after slicing to `Widget`. Returns `""` for `ButtonWidget`. |

Copy semantics: a widget behaves like a `shared_ptr` handle. A copy shares the component, the value and the context. A moved-from widget cannot be used. Because copying slices safely, `std::vector<Widget>` works (see `apps/monitor.cpp`).

### 4.2 Widget classes

| Class | Extra constructor args | `value()` | Interactive | Writes |
|---|---|---|---|---|
| `InputWidget` | `PVPutType put_type, Color fg = Black, Color hover = GrayLight` | `const std::string&` | yes | on Enter, parsed as `Integer`, `Double` or `String` |
| `ButtonWidget` | `const std::string& label, ButtonOption op = ButtonOption::Ascii(), int press_val = 1` | n/a | yes | `press_val` on click |
| `Monitor<T>` | none | `const T&` | no | never |
| `ChoiceWidget` | `ChoiceStyle style` (`Vertical`, `Horizontal` (toggle), `Dropdown`) | `const pace::Enum&` | yes | the index to field `"value.index"` |
| `BitsWidget` | `BitRange{start, end}` (end is exclusive), `Color on = Green, Color off = GrayDark` | `const int&` | no | never |
| `SliderWidget` | `SliderRange{min=0, max=100, increment=5}`, `Color active = White, Color inactive = GrayDark` | `const double&` | yes | double on change |

Notes:
- `Monitor<T>` renders `text(...)` for `std::string`, arithmetic types and `pace::Enum` (the choice string). For other types (for example `std::vector<double>`) it renders `"<pv_name>"`. Read `value()` for those.
- `Monitor<std::string>` on a double PV is formatted with the record's PREC. This is usually the best choice for readbacks. `Monitor<double>` formats with `std::to_string`.
- `Monitor<int>` on an enum PV holds the index. `Monitor<std::string>` on an enum PV holds the choice string.
- `InputWidget` clears its text when the PV disconnects, like MEDM. Each `sync()` with new data overwrites the text, even while the user types.
- PV writes are sent only if the PV is connected. Parse errors in `InputWidget` are ignored.

### 4.3 EPICSColor decorators

Each decorator takes a widget (`const Widget&`), not a component. A disconnected widget is drawn white on white, like MEDM.

| Decorator | Connected style |
|---|---|
| `EPICSColor::edit(w)` | light blue bg, black fg (controls) |
| `EPICSColor::readback(w)` | gray bg, dark blue fg |
| `EPICSColor::menu(w)` | dark green bg, white fg |
| `EPICSColor::link(w)` | purple-blue bg, black fg (link fields) |
| `EPICSColor::custom(w, deco)` | `deco` |
| `EPICSColor::background()` | gray bg, no connection check |

`unicode::rectangle(n)` returns n full blocks. Other constants: `unicode::full_block`, `green_circle`, `red_circle`.

---

## 5. Application patterns

### 5.1 Minimal app

```cpp
#include <ftxui/component/component.hpp>
#include <pvtui/pvtui.hpp>

using namespace ftxui;
using namespace pvtui;

static constexpr std::string_view HELP = R"(
pvtui_myapp - ...
Usage:
    pvtui_myapp [--prefix P] <record>
)";

int main(int argc, char* argv[]) {
    pvtui::App app(argc, argv, {"--prefix"});
    if (app.args.help(HELP)) {
        return EXIT_SUCCESS;
    }
    auto pos = app.args.positional_args();
    if (pos.size() != 2) {
        std::cout << HELP;
        return EXIT_FAILURE;
    }
    const std::string rec = app.args.param("--prefix") + pos[1];

    InputWidget val(app, rec + ".VAL", PVPutType::Double);
    Monitor<std::string> rbv(app, rec + ".RBV");
    ChoiceWidget scan(app, rec + ".SCAN", ChoiceStyle::Dropdown);
    ButtonWidget proc(app, rec + ".PROC", " PROC ");

    auto main_container = Container::Vertical({
        val.component(),
        scan.component(),
        proc.component(),
    }) | Renderer([&](Element) {
        return vbox({
            hbox({text("VAL: "), val.component()->Render() | EPICSColor::edit(val) | size(WIDTH, EQUAL, 12)}),
            hbox({text("RBV: "), text(rbv.value()) | EPICSColor::readback(rbv)}),
            hbox({scan.component()->Render() | EPICSColor::edit(scan), filler(),
                  proc.component()->Render() | EPICSColor::edit(proc)}),
        }) | border | size(WIDTH, EQUAL, 40) | center;
    });

    app.run(main_container);
}
```

Rules shown in this example:
- Put only interactive components in the `Container`, in the keyboard navigation order you want. Their order in the container sets the Tab and arrow-key order.
- `Renderer([&](Element) {...})` as a decorator keeps the container's focus handling, and you control the layout. Ignore the `Element` argument and call `w.component()->Render()` for each widget in each frame.
- Read-only values: use `text(monitor.value())` or `monitor.component()->Render()`.

### 5.2 Reusable panel (ComponentBase subclass)

This pattern is from `apps/motor/motor_display.*` and `apps/sequence.cpp`.
```cpp
class Panel : public ftxui::ComponentBase {
  public:
    Panel(pace::Context& ctxt, const std::string& rec)
        : val_(ctxt, rec + ".VAL", pvtui::PVPutType::Double), rbv_(ctxt, rec + ".RBV") {
        Add(ftxui::Container::Vertical({val_.component()}) |
            ftxui::Renderer([this](ftxui::Element) { return render(); }));
    }
  private:
    pvtui::InputWidget val_;
    pvtui::Monitor<std::string> rbv_;
    ftxui::Element render();
};
auto panel = ftxui::Make<Panel>(app.context, "xxx:m1");
```
- Create the panel with `ftxui::Make<T>` (a `shared_ptr`).
- In the constructor, capture `[this]`, not `[&]`. `[&]` keeps references to constructor locals after the constructor returns.

### 5.3 Dynamic set of PVs

```cpp
std::vector<Widget> widgets;
for (auto& n : names) {
    widgets.push_back(Monitor<std::string>(app, n));
}
// render: widget.pv_name(), widget.component()->Render(), widget.value_as_string()
```
For a class that is not copyable, or to keep the derived type, use `std::vector<std::unique_ptr<T>>`.

### 5.4 Arrays and direct context use

Use `Monitor<std::vector<double>>` for waveforms. To bind a preallocated buffer, or any variable that does not belong to a widget, use the context directly (from `apps/sr.cpp`):
```cpp
std::vector<double> buf(1440, 0.0);   // must outlive app.context
app.context.connect("S:UserOpsCurrent");
app.context.bind(buf, "S:UserOpsCurrent");
```
Other context calls:
- `app.context.put(pv, value)`
- `app.context.get<T>(pv)`, which returns an optional
- `app.context[pv].connected()`

See `references/pace.md`.

### 5.5 View switching

Use these patterns:
- `Container::Tab(children, &selected)` with buttons or a `Menu` that change `selected`.
- `component | Maybe([&]{ return show; })`.
- `CatchEvent` for hotkeys.

`apps/motor/motor.cpp` combines the three.

### 5.6 CLI conventions in the existing apps

- `static constexpr std::string_view CLI_HELP_MSG` with Usage, Options and Examples sections, ending with the repo URL.
- `--prefix` is prepended to every positional PV or record name.
- Exit with `EXIT_SUCCESS` after help. On bad arguments, print the help and exit with `EXIT_FAILURE`.
- Executables are named `pvtui_<name>`.

---

## 6. Protocols

- The default is CA. `--provider pva` sets the default for the whole app.
- To set the protocol for one PV, use a prefix: `"pva://IOC:pv"` or `"ca://IOC:pv"`. CA and PVA can be mixed in one context.
- For PVA enums, `ChoiceWidget` writes `value.index`.

---

## 7. Pitfalls

1. **`App` is ambiguous with `using namespace ftxui;`** because `ftxui::App` exists in v7. Always write `pvtui::App`.
2. **Lifetime.** pace stores raw pointers to bound variables and has no `unbind`.
   - Widgets and bound variables must stay alive while `context.sync()` can run, which means for the whole `app.run()`.
   - Declare widgets after `app`.
   - Do not destroy a widget (for example by erasing it from a vector) while the loop runs, unless a copy of it is still alive.
3. **Do not put two copies of one widget's component into FTXUI containers.** A copy shares the component, and a component can have only one parent.
4. **EPICSColor takes the widget**: `EPICSColor::edit(w)`, not `EPICSColor::edit(w.component())`.
5. **Call `component()->Render()` in each frame.** Never cache an `Element`.
6. **A custom `main_loop` must call `context.sync()`, `PostEvent(Event::Custom)` and `loop.RunOnce()`.** If one is missing, there are no PV updates, no redraws, or no input.
7. **Nothing redraws without an event.** If you change the UI state from outside FTXUI, post `Event::Custom`.
8. **Do not call `sync()` or touch bound variables from other threads.** pace callbacks run on CA/PVA threads, and the stage mutex protects only pace's internal state.
9. **Non-interactive components in a Container** (for example `Monitor`, `BitsWidget`) are harmless but useless there. Leave them out.
10. **`size()` is a decorator**: `e | size(WIDTH, EQUAL, 10)`. A size constraint without content gives a blank area. Use `filler()` for flexible space.
11. **`Container::Tab` has no keyboard navigation between tabs.** Control its selector from outside.
12. **The `InputWidget` text is overwritten by monitor updates.** For PVs that update fast, prefer a separate `Monitor` readback, and use the input only for setpoints.
13. **Code style.**
    - clang-format: LLVM base, 4-space indent, 110 columns, `int* p`.
    - Includes: std first, then FTXUI, then pace, then pvtui, all with `<>`.
    - Library code: `snake_case` functions and a `trailing_` underscore for private members.
