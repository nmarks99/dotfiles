# pace API reference

pace is a header-only C++17 EPICS client library (`<pace/pace.hpp>`, `namespace pace`).
- Repo: https://github.com/nmarks99/pace. pvtui pins a commit hash because pace has no tags.
- The CMake target `pace::pace` provides only the include path. The consumer must link `ca`, `Com` and `pvxs`. `pvtui::pvtui` does this for you.

## Model

- Each channel holds a staged `ValueVariant` that the CA or PVA callback thread updates under a mutex.
- `bind(var)` registers a raw pointer to `var`.
- `sync()`, called from your thread, copies the staged value into every bound variable, with type conversion. It returns true if new data arrived.
- Bound variables must outlive the Context. There is no `unbind`.
- If the CA context already exists, it must be preemptive. Otherwise pace creates a preemptive context and destroys it when the last reference is released.

## Types

```cpp
struct Enum {
    std::vector<std::string> choices;
    std::string choice;
    int index = 0;
};

// detail::ValueVariant
std::variant<std::monostate, double, int, std::string, std::vector<double>, std::vector<int>, Enum>
```

Conversion to the bound type `T` (`detail::convert<T>`):

| From | To | Result |
|---|---|---|
| same type | same type | copy |
| `Enum` | arithmetic | `index` |
| `Enum` | `std::string` | `choice` |
| `double` | integral | truncated; nullopt if the value is out of range or not finite |
| `double`/`int` | arithmetic | `static_cast` |
| `double` | `std::string` | fixed notation with the record PREC (default 4) |
| `int` | `std::string` | `std::to_string` |
| anything else | | nullopt; the target is unchanged |

Conversion between `vector<double>` and `vector<int>` is not supported.

For PVA, you can also bind a `pvxs::Value`. Field path `""` is the whole structure. A named field path selects one sub-field.

## Context

```cpp
pace::Context ctxt("ca");          // or "pva". Not copyable.

ChannelBase& connect(const std::string& pv, double timeout = 0.0);  // timeout > 0: wait, throw on timeout
void connect(std::initializer_list<std::string> pvs, double timeout = 0.0);
void connect(const std::string& prefix, std::initializer_list<std::string> pvs, double timeout = 0.0);

template <class T> void bind(T& var, const std::string& pv, const std::string& field = "value");
void bind(pvxs::Value& var, const std::string& pv, const std::string& field = "");

bool sync();                       // all channels; true if any had new data
bool all_connected() const;

ChannelBase& get_channel(const std::string& pv);   // throws if not connected first
ChannelBase& operator[](const std::string& pv);    // same as get_channel

template <class T> bool put(const std::string& pv, const T& v, const std::string& field = "value");
template <class T> std::optional<T> get(const std::string& pv, double timeout = 1.0);
template <class T> std::optional<T> get(const std::string& pv, const std::string& field, double timeout = 1.0);
void monitor(const std::string& pv);                // monitor without binding
template <class T> std::optional<T> peek(const std::string& pv);  // latest staged value
```

- PV names can have a protocol prefix: `"ca://name"` or `"pva://name"`. The prefix is removed from the map key.
- `connect()` has no effect if the PV is already connected.
- Call `connect()` before `bind`, `put`, `get` or `get_channel`.

## ChannelBase

The class is not copyable. Its methods:
- `connected()`
- `put(value, field = "value")`, which returns false if the PV is disconnected
- `get<T>(timeout)` and `get<T>(field, timeout)`, which do a network round trip
- `bind(var, field)`
- `monitor()`
- `sync()`
- `peek<T>()`

The concrete classes are `CAChannel` and `PVAChannel`.

## Fields

- CA: append the field to the PV name (`"rec.DESC"`). The `field` argument is ignored.
- PVA: the `field` argument is a path in the structure. Examples:
  - `"value"` (the default)
  - `"value.index"`: write an NTEnum index
  - `"display.units"`

## Example without pvtui

```cpp
pace::Context ctxt;
double rbv = 0.0;
ctxt.connect("xxx:m1.RBV", 2.0);
ctxt.bind(rbv, "xxx:m1.RBV");
ctxt.connect("xxx:m1.VAL");
ctxt.put("xxx:m1.VAL", 1.5);
while (true) {
    if (ctxt.sync()) {
        std::cout << rbv << '\n';
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
}
```
