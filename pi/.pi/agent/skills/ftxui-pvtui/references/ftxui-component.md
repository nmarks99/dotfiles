# FTXUI v7 component reference

Include `<ftxui/component/component.hpp>` or `<ftxui/ftxui.hpp>`. Link `ftxui::component`.

## Core types

```cpp
using Component          = std::shared_ptr<ComponentBase>;
using Components         = std::vector<Component>;
using ComponentDecorator = std::function<Component(Component)>;
using ElementDecorator   = std::function<Element(Element)>;
template <class T, class... Args> std::shared_ptr<T> Make(Args&&...);
```
- `comp | ComponentDecorator`, `comp | ElementDecorator`, `comp |= ...`.
- An `ElementDecorator` applied to a component decorates its render output.

`Ref<T>`, `ConstRef<T>`, `StringRef`, `ConstStringRef` and `ConstStringListRef` take either a value or a pointer. Pass a pointer when the component must see later changes.

## ComponentBase

The class is not copyable and not movable. Create instances with `Make<T>(...)`.

Virtual methods:
- `Element OnRender()`
- `bool OnEvent(Event)`
- `void OnAnimation(animation::Params&)`
- `Component ActiveChild()`
- `bool Focusable() const`
- `void SetActiveChild(ComponentBase*)`

Other methods:
- `Render()`, `Add(Component)`, `Detach()`, `DetachAllChildren()`
- `ChildAt(i)`, `ChildCount()`, `Parent()`, `Index()`
- `Active()`, `Focused()`, `TakeFocus()`
- `SetActiveChild(Component)`
- protected: `CaptureMouse(event)`, `children()`

The default `OnRender` and `OnEvent` pass the call to child 0, or to the active child. The usual subclass pattern is to `Add()` one container in the constructor.

## Containers

| Container | Notes |
|---|---|
| `Container::Vertical(children[, int* selector])` | Up and down arrows; Tab |
| `Container::Horizontal(children[, int* selector])` | Left and right arrows |
| `Container::Tab(children, int* selector)` | Shows only `children[*selector]`. Has no keyboard navigation of its own. |
| `Container::Stacked(children)` | Overlapping `Window`s; the last child is on top |

## Built-in components

| Component | Signature | Option fields |
|---|---|---|
| Button | `Button(label, on_click, ButtonOption = Simple())` | presets `Ascii`, `Simple`, `Border`, `Animated(...)`. Fields `label`, `on_click`, `transform(EntryState)`, `animated_colors` |
| Input | `Input(StringRef content, StringRef placeholder, InputOption)` | `content`, `placeholder`, `transform(InputState)`, `password`, `multiline` (default **true**), `insert`, `on_change`, `on_enter`, `cursor_position`. Presets `Default`, `Spacious` |
| Menu | `Menu(entries, int* selected, MenuOption = Vertical())` | presets `Horizontal`, `HorizontalAnimated`, `Vertical`, `VerticalAnimated`, `Toggle`. Fields `entries_option.transform`, `underline`, `direction`, `on_change`, `on_enter`, `focused_entry`, `elements_prefix`, `elements_infix`, `elements_postfix` |
| Toggle | `Toggle(entries, int* selected)` | horizontal menu |
| Radiobox | `Radiobox(entries, int* selected, RadioboxOption)` | `transform`, `on_change`, `focused_entry` |
| Checkbox | `Checkbox(label, bool* checked, CheckboxOption)` | `transform`, `on_change` |
| Dropdown | `Dropdown(entries, int* selected)` or `Dropdown(DropdownOption)` | `open`, `checkbox`, `radiobox`, `transform(open, checkbox_el, radiobox_el)` |
| Slider | `Slider(label, Ref<T> value, min, max, inc)` or `Slider(SliderOption<T>)` | `value`, `min`, `max`, `increment`, `direction`, `color_active`, `color_inactive`, `on_change` |
| ResizableSplit | `ResizableSplitLeft`, `Right`, `Top`, `Bottom(main, back, int* size)` | or `ResizableSplit(ResizableSplitOption)` with `min`, `max`, `separator_func` |
| Window | `Window(WindowOptions{.inner, .title, .left, .top, .width, .height, ...})` | put it in `Container::Stacked` |
| MenuEntry | `MenuEntry(label, MenuEntryOption)` | for menus built from components |

`EntryState` has these fields: `label`, `state`, `active`, `focused`, `index`. `InputState` has these fields: `element`, `hovered`, `focused`, `is_placeholder`.

Single-line input: set `opt.multiline = false`. If you do not, Enter inserts a newline.

## Decorators and wrappers

| Function | Notes |
|---|---|
| `Renderer(std::function<Element()>)` | Non-focusable leaf |
| `Renderer(std::function<Element(bool focused)>)` | Focusable leaf |
| `Renderer(Component child, std::function<Element()>)` | Keeps the child's events; you supply the render |
| `comp \| Renderer([](Element inner) {...})` | Changes the render output and keeps the focus handling |
| `CatchEvent(comp, fn)` / `comp \| CatchEvent(fn)` | `fn(Event) -> bool`. Returns true to consume the event. Runs before the child gets the event. |
| `Maybe(comp, const bool*)` / `Maybe(comp, std::function<bool()>)` and the decorator forms | Show or hide a component |
| `Modal(main, modal, const bool* show)` / `main \| Modal(modal, &show)` | Overlay |
| `Collapsible(label, child, Ref<bool> show)` | Show and hide a child with a label |
| `Hoverable(comp, bool*)`, `Hoverable(comp, on_change(bool))`, `Hoverable(comp, on_enter, on_leave)` | Mouse hover |

## App (formerly ScreenInteractive)

Include `<ftxui/component/app.hpp>`. `ScreenInteractive` is still an alias in `screen_interactive.hpp`.

Factories:
- `App::Fullscreen()`
- `FullscreenPrimaryScreen()`
- `FullscreenAlternateScreen()`
- `FitComponent()`
- `TerminalOutput()`
- `FixedSize(w, h)`

Methods:
- `Loop(component)` blocks until the app exits.
- `Exit()` and `ExitLoopClosure()`.
- `Post(Task)` and `PostEvent(Event)` are thread-safe.
- `RequestAnimationFrame()`.
- `TrackMouse(bool)`, `HandlePipedInput(bool)`.
- `ForceHandleCtrlC(bool)`, `ForceHandleCtrlZ(bool)`.
- `WithRestoredIO(Closure)` runs a closure with normal terminal I/O, for example to start an editor.
- `GetSelection()`, `SelectionChange(cb)`.
- `CaptureMouse()`.
- `App::Active()`.
- Terminal queries: `TerminalName()`, `TerminalEmulatorName()` and related methods.

`App` in the global `ftxui` namespace conflicts with `pvtui::App`. In pvtui code, write the name with its namespace.

## Loop

```cpp
#include <ftxui/component/loop.hpp>
ftxui::Loop loop(&screen, component);   // non-copyable, non-movable
while (!loop.HasQuitted()) {
    loop.RunOnce();                      // non-blocking
    std::this_thread::sleep_for(std::chrono::milliseconds(16));
}
```
Other methods: `Run()` blocks until the app exits. `RunOnceBlocking()` waits for one event.

## Events (`<ftxui/component/event.hpp>`, `<ftxui/component/mouse.hpp>`)

- Constants:
  - Arrows: `ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown`, and the `*Ctrl` forms.
  - Other keys: `Backspace`, `Delete`, `Return`, `Escape`, `Tab`, `TabReverse`, `Insert`, `Home`, `End`, `PageUp`, `PageDown`, `F1` to `F12`.
  - Letters: `a` to `z` and `A` to `Z`, each with `Ctrl*`, `Alt*` and `CtrlAlt*` forms.
  - `Custom`: forces a redraw.
- Factories:
  - `Event::Character(char | wchar_t | string_view)`
  - `Event::Special(string_view | {bytes})`, for app-defined events, for example `Event::Special("MY_EVT")`
- Query methods: `is_character()`, `character()`, `is_mouse()`, `mouse()`, `input()`, `DebugString()`.
- `Mouse` fields:
  - `button`: `Left`, `Middle`, `Right`, `None`, `WheelUp`, `WheelDown`, `WheelLeft`, `WheelRight`
  - `motion`: `Released`, `Pressed`, `Moved`
  - `shift`, `meta`, `control`, `x`, `y`

```cpp
root |= CatchEvent([&](Event e) {
    if (e == Event::Character('q') || e == Event::Escape) { screen.Exit(); return true; }
    if (e.is_mouse() && e.mouse().button == Mouse::WheelUp) { /* ... */ return true; }
    return false;
});
```

Events go from the root to the focused child through `OnEvent`. Containers handle the navigation keys only if the active child does not consume the key.

## Animation (`<ftxui/component/animation.hpp>`)

- `animation::RequestAnimationFrame()` asks for one more frame.
- Override `OnAnimation(animation::Params& p)` and use `p.duration()`.
- `animation::Animator(float* value, float to, Duration, easing, delay)`.
- Easing functions are in `animation::easing`: `Linear`, `Quadratic*`, `Cubic*`, `Quartic*`, `Quintic*`, `Sine*`, `Circular*`, `Exponential*`, `Elastic*`, `Back*`, `Bounce*`. Each has `In`, `Out` and `InOut` forms.
