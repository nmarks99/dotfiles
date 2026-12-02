# FTXUI v7 DOM reference

Include `<ftxui/dom/elements.hpp>` or the umbrella header `<ftxui/ftxui.hpp>`. Everything is in `namespace ftxui`.
Link `ftxui::dom` for static output, or `ftxui::component` for interactive apps.

Changes in v7:
- Text arguments are `std::string_view`.
- `text()` and `vtext()` accept `\n`.
- `Pixel` is renamed to `Cell`, and `Image` to `Surface`. Aliases are kept.
- New `*_factor` flex decorators.
- `hbox`, `vbox` and `dbox` accept any container of `Element`.

## Core types

```cpp
using Element   = std::shared_ptr<Node>;
using Elements  = std::vector<Element>;
using Decorator = std::function<Element(Element)>;
```

`|` applies a decorator: `text("x") | bold | border | color(Color::Red)`.
- It also works on `Elements`.
- It also joins two decorators: `Decorator d = bold | dim;`.
- `e |= deco` applies the decorator in place.

## Content

| Function | Notes |
|---|---|
| `text(sv)` | Single line, or several lines with `\n` |
| `vtext(sv)` | Vertical text |
| `paragraph(sv)` and `paragraphAlignLeft`, `Right`, `Center`, `Justify` | Word-wrapping |
| `emptyElement()` | Empty element |
| `spinner(charset 0..21, frame)` | Animated spinner |
| `gauge(f)`, `gaugeLeft`, `Right`, `Up`, `Down`, `gaugeDirection(f, Direction)` | Progress bar, f in 0..1 |
| `graph(GraphFunction)` | `std::vector<int>(int w, int h)` |
| `canvas(...)` | See below |

## Layout

| Function | Notes |
|---|---|
| `hbox(...)` / `vbox(...)` | Row / column. Accepts `{a, b}`, variadic args, or a container. |
| `dbox(...)` | Overlay; the last element is on top |
| `gridbox(std::vector<Elements>)` | Rows and columns are aligned |
| `flexbox(Elements, FlexboxConfig)` | CSS-like |
| `hflow` / `vflow` | Flexbox with row or column direction and wrap |
| `filler()` | Expandable blank space |

Flex:
- `flex`, `flex_grow`, `flex_shrink`, `notflex`
- `xflex*` and `yflex*` for one axis
- `flex_factor(grow, shrink)`, `flex_grow_factor(n)`, `flex_shrink_factor(n)`, and the `x` and `y` forms of each

Size: `e | size(WIDTH|HEIGHT, LESS_THAN|EQUAL|GREATER_THAN, n)`.

Alignment: `hcenter`, `vcenter`, `center`, `align_right`.

```cpp
FlexboxConfig c;
c.Set(FlexboxConfig::Direction::Row).Set(FlexboxConfig::Wrap::Wrap)
 .Set(FlexboxConfig::JustifyContent::SpaceBetween).Set(FlexboxConfig::AlignItems::Center).SetGap(1, 0);
```

## Borders and separators

- Borders:
  - `border`, `borderLight`, `borderDashed`, `borderHeavy`, `borderDouble`, `borderRounded`, `borderEmpty`
  - `borderStyled(BorderStyle[, Color])`, `borderStyled(Color)`, `borderWith(Cell)`
- `window(Element title, Element content, BorderStyle = ROUNDED)`.
- `BorderStyle` values: `LIGHT`, `DASHED`, `HEAVY`, `DOUBLE`, `ROUNDED`, `EMPTY`.
- Separators:
  - `separator`, `separatorLight`, `separatorDashed`, `separatorHeavy`, `separatorDouble`, `separatorEmpty`
  - `separatorStyled(BorderStyle)`, `separatorCharacter(sv)`, `separator(Cell)`
  - `separatorHSelector`, `separatorVSelector`

## Style

- Text style: `bold`, `dim`, `italic`, `inverted`, `underlined`, `underlinedDouble`, `blink`, `strikethrough`.
- Colors: `color(Color)`, `bgcolor(Color)`, `color(LinearGradient)`, `bgcolor(LinearGradient)`.
- Links: `hyperlink(url)`.
- `automerge` joins adjacent box-drawing characters.
- Selection: `selectionColor`, `selectionBackgroundColor`, `selectionForegroundColor`, `selectionStyle(fn)`, `selectionStyleReset`.

## Frames, focus and boxes

- `frame`, `xframe`, `yframe`: scrollable areas that scroll to keep the `focus`ed child visible.
- `focus(e)`, `focusPosition(x, y)`, `focusPositionRelative(fx, fy)`.
- `vscroll_indicator`, `hscroll_indicator`.
- Cursor shape: `focusCursorBlock`, `focusCursorBar`, `focusCursorUnderline`, each with a `Blinking` form.
- `reflect(Box& box)` stores the rendered box. Use it for mouse hit tests, with `box.Contain(x, y)`.
- `clear_under` clears the cells below an element, for use with `dbox`.

## Canvas

Coordinates have sub-cell resolution. One cell is 2x4 braille points.
```cpp
auto e = canvas(100, 48, [](Canvas& c) {
    c.DrawPointLine(0, 0, 99, 47, Color::Red);
    c.DrawBlockCircleFilled(50, 24, 10, Color::Blue);
    c.DrawText(0, 0, "label");    // x multiple of 2, y multiple of 4
});
```
Draw functions:
- `DrawPoint[On|Off|Toggle]`, `DrawPointLine`, `DrawPointCircle[Filled]`, `DrawPointEllipse[Filled]`
- The `DrawBlock*` forms of the same functions (2x2 resolution)
- `DrawText`, `DrawCell`, `DrawImage`, `DrawSurface`

## Table

```cpp
Table t({{"Name", "Value"}, {"x", "1"}});    // also std::vector<std::vector<Element>>
t.SelectAll().Border(LIGHT);
t.SelectRow(0).Decorate(bold);
t.SelectColumn(1).DecorateCells(align_right);
Element e = t.Render();
```
- Selection: `SelectAll`, `SelectRow(s)`, `SelectColumn(s)`, `SelectCell`, `SelectRectangle`.
- Selection methods: `Border`, `Separator`, `Decorate`, `DecorateCells`, `DecorateAlternateRow`, `DecorateAlternateColumn`, `DecorateCellsAlternate*`.

## Color (`<ftxui/screen/color.hpp>`)

- Default: `Color::Default`.
- Palette16: `Black`, `Red`, `Green`, `Yellow`, `Blue`, `Magenta`, `Cyan`, `GrayLight`, `GrayDark`, `White`, and the `*Light` forms.
- Palette256: named colors such as `Color::DarkBlue` and `Color::Grey50`.
- True color:
  - `Color::RGB(r, g, b)`, `Color::HSV(h, s, v)`, and the `RGBA`/`HSVA` forms
  - `Color::Interpolate(t, a, b)`
  - `0xFF8000_rgb` (a literal operator)
- Gradients: `LinearGradient(angle, c1, c2)`, or `LinearGradient().Angle(45).Stop(c1).Stop(c2)`.
- Terminal support: `Terminal::ColorSupport()` and `Terminal::SetColorSupport(...)`.

## Static output (no event loop)

```cpp
auto doc = vbox({text("hello") | bold}) | border;
auto screen = Screen::Create(Dimension::Full(), Dimension::Fit(doc));
Render(screen, doc);
screen.Print();
```
Dimension helpers: `Dimension::Fixed(n)`, `Full()`, `Fit(elem)`.
