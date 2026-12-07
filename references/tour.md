# Zen C Tour - Syntax Cheat Sheet

Source: Zen C tour, pages 1-17 (https://zenc-lang-ce.github.io/docs/tour/...), the standard library overview, and the 0.4.4 to 0.5 migration guide. Updated for Zen C 0.5.x.

Caveat: prose is condensed. Items marked "not documented" were not covered by the tour.

0.5 reminders: `print`, `println`, `eprint` and `eprintln` are functions of `std/io.zc` that take ONE string, so `import "std/io.zc"` is needed. Only `f"..."` interpolates. Lambdas and `match` arms use `=>`. `autofree`, `async`/`await`, `unless`, `guard`, `repeat` and `do...while` are removed.

---

## 1. Variables and Constants
URL: https://zenc-lang-ce.github.io/docs/tour/01-variables-constants/

```
def MAX_SIZE = 1024;
let buffer: char[MAX_SIZE]; // Valid array size
```
- `def` = manifest constant, compile-time only (folded into code). Use for array sizes and magic numbers.

```
let x = 10;             // Mutable
x = 20;                 // OK

let y: const int = 10;  // Read-only (Type qualified)
// y = 20;              // Error: cannot assign to const
```
- `let` = runtime variable, mutable by default. `const` is a type qualifier written after `:`.

- Type inference: initialized `let` variables get inferred types. Compiles to C23 `auto`, or GCC `__auto_type`.

---

## 2. Primitive Types
URL: https://zenc-lang-ce.github.io/docs/tour/02-primitive-types/

Integer types:
- `int`, `uint`: 32-bit signed / unsigned. `int` is guaranteed 32-bit on all architectures.
- `I8`..`I128` / `i8`..`i128`: fixed-width signed.
- `U8`..`U128` / `u8`..`u128`: fixed-width unsigned.
- `isize`, `usize`: pointer-sized. Use for indexing and pointer arithmetic.
- `byte`: alias for `U8`.
- `iN`, `uN` (e.g. `i256`, `u42`): arbitrary bit-width, mapped to C23 `_BitInt(N)`.
- C interop: `c_char`, `c_uchar`, `c_short`, `c_ushort`, `c_int`, `c_uint`, `c_long`, `c_ulong`, `c_longlong`, `c_ulonglong` (0.4.x names `c_long_long`/`c_ulong_long` are gone). Use only for FFI (sizes vary by platform).

Other types:
- `F32`/`f32`, `F64`/`f64`: floats.
- `bool`: `true` / `false`.
- `char`: single character.
- `string`: null-terminated C string (see "string" in section 17 for growable `std/string`).
- `U0`, `u0`, `void`: empty type.
- `rune`: Unicode scalar (UTF-32 code point).

Literals:
```
123   0xFF   0o755   0b1011   1_000_000   0b_1111_0000
3.14   1e-5   1.2E3   3_14.15_92
```
- `0123` is decimal 123 (leading zero does NOT mean octal).

Runes and casts (docs example):
```
import "std.zc"
import "std/io.zc"

fn main() {
    let c = 'a';
    println(f"The character '{c}' has a code of {(int)c} in ASCII/Unicode");

    let code = 97;
    println(f"The code {code} corresponds to the character {(char)code}");

    let r: rune = '🚀';
    println(f"The rune '{r}' has a code of {(uint)r} in Unicode");

    let r_code: uint = 128640;
    println(f"The code {r_code} corresponds to the rune '{(rune)r_code}'");

    let r_esc: rune = '\u{2764}';
    println(f"The rune '{r_esc}' has code {(uint)r_esc} (0x{(uint)r_esc:X})");
}
```
- Cast syntax: `(type)expr`, e.g. `(int)c`, `(char)code`, `(rune)r_code`.
- Format specifier inside the braces of an `f"..."`: `{expr:X}` prints hex.
- Rune literals: `'a'`, `'🚀'`, `'\u{2764}'`.

---

## 3. Aggregate Types
URL: https://zenc-lang-ce.github.io/docs/tour/03-aggregate-types/

Arrays (fixed size, value semantics):
```
def SIZE = 5;
let ints: int[SIZE] = [1, 2, 3, 4, 5];
let zeros: [int; SIZE]; // Zero-initialized
```

Tuples:
```
let pair = (1, "Hello");
let x = pair.0;  // 1
let s = pair.1;  // "Hello"

fn add_and_subtract(a: int, b: int) -> (int, int) {
    return (a + b, a - b);
}

let result = add_and_subtract(3, 2);
let sum = result.0;   // 5
let diff = result.1;  // 1

let (sum, diff) = add_and_subtract(3, 2);   // destructuring
let (a: string, b: u8) = ("hello", 42);     // typed destructuring
let (x, y: i32) = (1, 2);                   // mixed
```

Structs:
```
struct Point {
    x: int;
    y: int;
}

let p = Point { x: 10, y: 20 };

struct Flags {       // bitfields
    valid: U8 : 1;
    mode:  U8 : 3;
}
```
- Fields are separated by `;`. Structs use move semantics by default.
- `.` works through pointers (auto-dereference).

Opaque structs (fields private to defining module, stack allocation still allowed):
```
// In user.zc
opaque struct User {
    id: int;
    name: string;
}

fn new_user(name: string) -> User {
    return User{id: 1, name: name}; // OK: Inside module
}

// In main.zc
import "user.zc";

fn main() {
    let u = new_user("Alice");
    // let id = u.id; // Error: Cannot access private field 'id'
}
```

Enums (tagged unions, plain and with payloads):
```
enum Shape {
    Circle(float),      // Holds radius
    Rect(float, float), // Holds width, height
    Point               // No data
}
```
- Pattern matching on enums: see section 5 (`Shape::Circle(r) => ...`).

Unions (C-style, unsafe access):
```
union Data {
    i: int;
    f: float;
}
```

SIMD vectors (`@vector(N)` types from `std/simd.zc`):
```
import "std/simd.zc";

fn main() {
    let a = f32x4{v: 1.0};              // Broadcast: {1.0, 1.0, 1.0, 1.0}
    let b = f32x4{1.0, 2.0, 3.0, 4.0};  // Per-element init
    let c = a + b;                       // Element-wise addition
    let x = c[0];                        // Element access (float)
}
```

Type aliases:
```
alias ID = int;
alias PointMap = Map<string, Point>
alias OpFunc = fn(int, int) -> int
```

Opaque type aliases (distinct type outside defining module, no wrapper struct overhead):
```
// In library.zc
opaque alias Handle = int;

fn make_handle(v: int) -> Handle {
    return v; // Implicit conversion allowed inside module
}

// In main.zc
import "library.zc";

fn main() {
    let h: Handle = make_handle(42);
    // let i: int = h; // Error: Type validation failed
    // let h2: Handle = 10; // Error: Type validation failed
}
```

---

## 4. Functions & Lambdas
URL: https://zenc-lang-ce.github.io/docs/tour/04-functions-lambdas/

Functions and named args:
```
fn add(a: int, b: int) -> int {
    return a + b;
}

add(a: 10, b: 20);
```
- Named arguments must follow parameter order. `add(b: 20, a: 10)` is invalid.

Const arguments (type qualifier, not a manifest constant):
```
fn print_val(v: const int) {
    // v = 10; // Error: Cannot assign to const variable
    println(f"{v}");
}
```

Default arguments (trailing params; literal, expression, or struct constructor):
```
fn increment(val: int, amount: int = 1) -> int {
    return val + amount;
}

fn offset(val: int, pad: int = 10 * 2) -> int {   // evaluated at call site
    return val + pad;
}

struct Config { debug: bool; }
fn init(cfg: Config = Config { debug: true }) {
    if cfg.debug { println("Debug Mode"); }
}

fn main() {
    increment(10);      // 11
    offset(5);          // 25
    init();             // Prints "Debug Mode"
}
```

Lambdas (closures):
```
let factor = 2;
let doubler = x => x * factor;                        // Arrow syntax
let full = fn(x: int) -> int { return x * factor; };  // Block syntax
let inferred = fn(x: int) { return x * factor; };     // Block syntax, return type inferred

// Capture by reference (block)
let val = 10;
let modify = fn[&]() { val += 1; };
modify(); // val is now 11

// Capture by reference (arrow)
let modify_arrow = [&] x => val += x;
modify_arrow(5); // val is now 16

// Multiple arguments
let sum_into = [&] (a, b) => val += (a + b);
sum_into(2, 2); // val is now 20

// Capture by value
let original = 100;
let implicit = x => original + x;       // implicit capture by value (no brackets)
let explicit = [=] x => original + x;   // explicit capture by value

// A value capture is the closure's own copy: the body may change it,
// the closure keeps it between calls, the original does not change.
let count = 0;
let next = fn() -> int { count += 1; return count; };
next(); next();                         // returns 1, then 2; count is still 0
```
- Default capture is by value. `[&]` captures by reference. `fn[&]()` is block syntax with capture.
- Lambdas and `match` arms use `=>`. `->` is only member access through a pointer and the return-type arrow: `x -> x * 2` is no longer a lambda (`p->value` reads a field). In the block form, `-> T` can be left out: it is inferred from the `return` values, or `void`.

Raw C function pointers (no closure overhead, C interop):
```
fn set_callback(cb: fn*(int)) {
    cb(42);
}

fn get_callback() -> fn*(int) {
    return my_handler;
}

let pptr: fn**(int) = &ptr;   // pointer to function pointer
```

Variadic functions:
```
fn log(lvl: int, fmt: char*, ...) {
    let ap: va_list;
    va_start(ap, fmt);
    vprintf(fmt, ap); // Use C stdio
    va_end(ap);
}
```

---

## 5. Control Flow
URL: https://zenc-lang-ce.github.io/docs/tour/05-control-flow/

Conditionals:
```
if x > 10 {
    print("Large");
} else if x > 5 {
    print("Medium");
} else {
    print("Small");
}

let y = x > 10 ? 1 : 0;                                              // ternary

let category = if (x > 100) { "huge" } else if (x > 10) { "large" } else { "small" };  // if-expression
```

Match (powerful alternative to `switch`):
```
match val {
    1         => { print("One") },
    2 || 3    => { print("Two or Three") },    // OR with ||
    4 or 5    => { print("Four or Five") },    // OR with 'or'
    6, 7, 8   => { print("Six to Eight") },    // OR with comma
    10 .. 15  => { print("10 to 14") },        // Exclusive range (Legacy)
    10 ..< 15 => { print("10 to 14") },        // Exclusive range (Explicit)
    20 ..= 25 => { print("20 to 25") },        // Inclusive range
    _         => { print("Other") },
}

// Destructuring enums
match shape {
    Shape::Circle(r)   => { println(f"Radius: {r}") },
    Shape::Rect(w, h)  => { println(f"Area: {w*h}") },
    Shape::Point       => { println("Point") },
}
```

Reference binding (inspect without moving; needed for move-only types like Option/Result/non-Copy structs):
```
let opt = Some(NonCopyVal{...});
match opt {
    Some(ref x) => {
        // 'x' is a pointer to the value inside 'opt'
        // 'opt' is NOT moved/consumed here
        println(f"{x.field}");
    },
    None => {}
}
```
- Nested patterns: not documented in tour beyond the examples above.
- Pattern guards (`if` in arms): not documented in tour.
- Struct patterns (`Opt { has: true, val: v } =>`) are an error: they were never implemented. Match on the field instead: `match o.has { true => ..., _ => ... }`.

Loops:
```
for i in 0..10 { ... }      // Exclusive (0 to 9)
for i in 0..<10 { ... }     // Exclusive (explicit)
for i in 0..=10 { ... }     // Inclusive (0 to 10)
for i in 0..10 step 2 { ... }
for i in 10..0 step -1 { ... }   // descending

for item in vec { ... }          // Vec or custom Iterable

for i, val in arr { ... }        // i = index, val = value
for i, val in 0..10 step 2 { ... }

let arr: int[5] = [1, 2, 3, 4, 5];
for val in arr {                 // iterate fixed-size array directly
    println(f"{val}");
}

while x < 10 { ... }

outer: loop {
    if done { break outer; }
}

for _ in 0..5 { ... }            // repeat N times (replaces the removed `repeat n { }`)
```

Removed in 0.5 (compile errors that name the replacement): `unless c { }` and `guard c else { }` are `if !c { }`; `repeat n { }` is `for _ in 0..n { }`; `do { } while c;` is `while`.

---

## 6. Operators
URL: https://zenc-lang-ce.github.io/docs/tour/06-operators/

Operator overloading: implement the method name on the struct. `Vec::index` is gone: use `v.get(i)` or `v[i]`.

| Category | Operator | Method |
|---|---|---|
| Arithmetic | `+ - * / % **` | `add, sub, mul, div, rem, pow` |
| Comparison | `== !=` | `eq, neq` |
| | `< > <= >=` | `lt, gt, le, ge` |
| Bitwise | `& \| ^` | `bitand, bitor, bitxor` |
| | `<< >>` | `shl, shr` |
| Unary | `-` | `neg` |
| | `!` | `not` |
| | `~` | `bitnot` |
| Index | `a[i]` | `get(a, i)` (only `get`; an old `index` method must be renamed) |
| | `a[i, j]` | `get(a, i, j)` |
| | `a[i] = v` | `set(a, i, v)` |

```
impl Point {
    fn add(self, other: Point) -> Point {
        return Point{x: self.x + other.x, y: self.y + other.y};
    }
}

let p3 = p1 + p2; // Calls p1.add(p2)

struct Matrix {
    data: int[9];
}

impl Matrix {
    fn get(self, row: int, col: int) -> int {
        return self.data[row * 3 + col];
    }
}

let m = Matrix{data: [1,0,0, 0,1,0, 0,0,1]};
let val = m[1, 2]; // Calls Matrix.get(m, 1, 2)
```

String equality:
- `string == string`: value comparison (like `strcmp`).
- `char* == char*`: pointer comparison.
- Mixed (e.g. `string == char*`): pointer comparison.

Built-in syntactic sugar (not overloadable):
```
x |> f(y)           // Pipeline: desugars to f(x, y)
val ?? default      // Null coalescing: default if val is NULL (pointers)
val ??= init        // Assigns if val is NULL
ptr?.field          // Safe navigation: accesses field only if ptr not NULL
res?                // Try operator: returns error if present (Result/Option)
```

Auto-dereference: `ptr.field` and `ptr.method()` dereference automatically, like `(*ptr).field`.

---

## 7. Printing and String Interpolation
URL: https://zenc-lang-ce.github.io/docs/tour/07-printing-interpolation/

`print`, `println`, `eprint` and `eprintln` are functions of `std/io.zc`. Each takes ONE string and prints it as text (a `%` is printed as is). Import `std/io.zc` to use them.
```
import "std/io.zc"

print("Loading... ");     // stdout, no newline
println("done");          // stdout + newline
eprint("warn ");          // stderr, no newline
eprintln("no config");    // stderr + newline
```
- The argument must be a string: `println(f"{n}")` prints a number. For `%d`-style formatting call `printf`.
- Removed in 0.5: `println "x"`, `print "x"`, the shorthands `"text";` (now `println("text");`), `"text"..;` (`print("text");`), `!"text";` (`eprintln("text");`), and the printf-style `print(fmt, ...)`.

Interpolation (only `f"..."`):
```
let x = 42;
let name = "Zen";
println(f"Value: {x}, Name: {name}");
let json = f"JSON: {{\"key\": \"value\"}}";   // {{ and }} are literal braces, only inside f"..."
```
- Only strings prefixed with `f` interpolate. Expressions go inside `{}`: `{x}`, `{w*h}`, `{x.field}`, `{(int)c}`, `{(uint)r:X}` (format specifier after `:`).
- A plain `"..."` is an ordinary string: `{` and `}` are plain characters, `{{`/`}}` are NOT escapes there. Checked with zc 0.5.2-rc3: `println("t {n}")` and `let s = "t {n}";` both compile and print `t {n}` (no error). The migration guide and reference/07 say this is a compile error "in this release"; zc 0.5.2-rc3 does not report it, so do not rely on either behaviour: write `f"..."` when you interpolate.
- `r"..."`: raw string, no interpolation and no escapes. `r'{"key": "value"}'` also works.

Multiline:
```
"""..."""      // plain: no interpolation
f"""..."""     // interpolates {expr}; {{ and }} are literal braces
r"""..."""     // raw: no interpolation, no escapes
```
- Useful for embedded languages (GLSL, HTML) and for generating C in `comptime`.

Input (`? "prompt"` is removed):
```
print("How old are you? ");
let line = readln();        // reads a line from stdin without the newline
if line != NULL {           // NULL at end of input
    let age = atoi(line);
    free(line);             // the caller frees the line
}
```
- Migration: `? "p" (a, b);` is `print("p");` then `readln(a, b);`; `? a, b;` is `readln(a, b);`.

---

## 8. Memory Management
URL: https://zenc-lang-ce.github.io/docs/tour/08-memory-management/

Defer (runs at scope exit, LIFO order):
```
let f = fopen("file.txt", "r");
defer fclose(f);
```
- `return`, `break`, `continue`, `goto` are NOT allowed inside a `defer` block.

`autofree` is removed in 0.5: write `let p = alloc(...); defer free(p);`, or implement `Drop`. `alloc`, `alloc_n` and `zalloc` return zeroed memory.

Resource semantics (move by default):
- Types with destructors (files, vectors, malloc'd pointers) are resources. Assignment moves ownership; the original becomes invalid ("Use of moved value").
- Passing a resource to a function moves it, unless passed by reference.
```
fn process(r: Resource) { ... } // 'r' is moved into function
fn peek(r: Resource*) { ... }   // 'r' is borrowed (reference)
```

Explicit clone:
```
let b = a.clone(); // calls 'clone' from the Clone trait
```

Opt-in Copy (assignment duplicates instead of moving):
```
struct Point { x: int; y: int; }
impl Copy for Point {} // Opt-in to implicit duplication

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = p1; // Copied. p1 stays valid.
}
```

Drop (RAII destructor):
```
impl Drop for MyStruct {
    fn drop(self) {
        self.free();
    }
}
```

Allocators: the memory page contains no allocator examples. See section 17 for `std/mem` and `std/arena` module names.

---

## 9. Object Oriented Programming
URL: https://zenc-lang-ce.github.io/docs/tour/09-oop/

Methods (defined with `impl`):
```
impl Point {
    // Static method (constructor convention): no `self`
    fn new(x: int, y: int) -> Self {
        return Point{x: x, y: y};
    }

    // Instance method: has `self`
    fn dist(self) -> float {
        return sqrt(self.x * self.x + self.y * self.y);
    }
}
```
- No `self` = static constructor style. With `self` = instance method.
- `Self` is used as a return type.
- Pointer or value for `self`: the tour examples write plain `self` and access `self.x`. For primitive types, the docs use `*self` (see below), which means `self` is a pointer there. `const self` is not documented.

Self shorthand (inside methods, `.field` means `self.field`):
```
impl Point {
    fn dist(self) -> float {
        return sqrt(.x * .x + .y * .y);  // same as self.x, self.y
    }
}
```

Primitive methods:
```
impl int {
    fn abs(self) -> int {
        return *self < 0 ? -(*self) : *self;
    }
}

let x = -10;
let y = x.abs(); // 10
let z = (-5).abs(); // 5 (literals supported)
```

Traits:
```
struct Circle { radius: f32; }

trait Drawable {
    fn draw(self);
}

impl Drawable for Circle {
    fn draw(self) { ... }
}

let circle = Circle{};
let drawable: Drawable = &circle;   // trait used as reference type
```

Iterable (custom types in `for-in`):
```
import "std/iter.zc"

struct MyIter {
    curr: int;
    stop: int;
}

impl MyIter {
    fn next(self) -> Option<int> {
        if self.curr < self.stop {
            self.curr += 1;
            return Option<int>::Some(self.curr - 1);
        }
        return Option<int>::None();
    }
}

impl MyRange {
    fn iterator(self) -> MyIter {
        return MyIter{curr: self.start, stop: self.end};
    }
}

for i in my_range {
    println(f"{i}");
}
```

Drop (destructor run at scope exit; moved variables are not dropped):
```
import "std/mem.zc"

struct Resource {
    ptr: void*;
}

impl Drop for Resource {
    fn drop(self) {
        if self.ptr != NULL {
            free(self.ptr);
        }
    }
}
```

Copy (marker trait; Copy types must not define Drop):
```
@derive(Copy)
struct Point { x: int; y: int; }

fn main() {
    let p1 = Point{x: 1, y: 2};
    let p2 = p1; // Copied! p1 remains valid.
}
```

Clone (explicit duplication of resource types):
```
import "std/mem.zc"

struct MyBox { val: int; }

impl Clone for MyBox {
    fn clone(self) -> MyBox {
        return MyBox{val: self.val};
    }
}

fn main() {
    let b1 = MyBox{val: 42};
    let b2 = b1.clone(); // explicit copy
}
```

Composition with `use`:
```
struct Entity { id: int; }

struct Player {
    use Entity;      // Mixin (unnamed): flattens fields; 'id' is directly on Player
    name: string;
}

struct Match {
    use p1: Player;  // Named: nests; accessed as match.p1
    use p2: Player;  // accessed as match.p2
}
```

Derive: `@derive(...)` auto-implements `Debug`, `Eq`, `Copy`, `Clone` (see section 12).

---

## 10. Generics
URL: https://zenc-lang-ce.github.io/docs/tour/10-generics/

```
// Generic struct
struct Box<T> {
    item: T;
}

// Generic function
fn identity<T>(val: T) -> T {
    return val;
}

// Multi-parameter
struct Pair<K, V> {
    key: K;
    value: V;
}
```
- Type parameters use `<T>` on struct and fn declarations. Instantiation syntax (e.g. `Box<int>{...}`) is shown only via `Option<int>::Some(...)` and `Map<string, Point>` elsewhere in the tour.

---

## 11. Concurrency
URL: https://zenc-lang-ce.github.io/docs/tour/11-concurrency/

Threads come from `std/thread.zc` (pthreads). `Thread::spawn` runs a function or closure in a new thread; `join` waits for it.
```
import "std/thread.zc"
import "std/io.zc"

fn fetch_data(id: int) {
    println(f"Worker {id} running in the background");
}

fn main() {
    let t = Thread::spawn(fn() {
        fetch_data(1);
    }).unwrap();
    t.join();
}
```
- `async fn` and `await` are removed in 0.5: call the function directly, or use `std/thread.zc`.

---

## 12. Advanced & Metaprogramming
URL: https://zenc-lang-ce.github.io/docs/tour/12-advanced/

Comptime blocks: see section 13 for full examples.

Embed (include file in program):
```
// Default (Slice_char)
let data = embed "assets/logo.png";

// Typed
let text = embed "shader.glsl" as string;    // C-string
let rom  = embed "bios.bin" as u8[1024];     // fixed array
let wav  = embed "sound.wav" as u8[];        // Slice_u8
```

Plugins:
```
import plugin "plugins/lisp" as lisp

fn main() {
    lisp! {
        (defun square (x) (* x x))
        (print (square 10))
    }
}
```

`#define` and `#include` in Zen C code are deprecated (warning): use `def` and `import`.

Conditional compilation with `@cfg`:
```
// Build with: zc build app.zc -DUSE_OPENGL
@cfg(USE_OPENGL)
import "opengl_backend.zc";

@cfg(USE_VULKAN)
import "vulkan_backend.zc";

@cfg(any(USE_OPENGL, USE_VULKAN))
fn init_graphics() { /* ... */ }

@cfg(not(USE_OPENGL))
@cfg(not(USE_VULKAN))
fn fallback_init() { println("No backend selected"); }
```
- Combinators: `not`, `any`, `all`.

Attributes:
- Built-ins in a table: `@required` (warn if result ignored), `@deprecated("msg")`, `@inline`, `@noinline`, `@packed`, `@align(N)`, `@constructor`/`@destructor`, `@unused`, `@weak`, `@section("name")`, `@noreturn`, `@pure`, `@cold`, `@hot`, `@export`, `@comptime`, `@cfg(...)`, `@ctype("type")` (overrides the C type of a parameter), CUDA `@global`/`@device`/`@host`.
- `@derive(...)` auto-implements `Debug`, `Eq`, `Copy`, `Clone`. `@derive(Eq)` generates `fn eq(self, other: T*)`, so `a == b` on non-Copy structs passes `b` by reference and does not move it.
- Unknown attributes pass through as GCC/Clang `__attribute__`.

Inline assembly:
```
asm {
    "nop"
    "mfence"
}

asm volatile {
    "rdtsc"
}

fn add_five(x: int) -> int {
    let result: int;
    asm {
        "mov {x}, {result}"
        "add $5, {result}"
        : out(result)
        : in(x)
        : clobber("cc")
    }
    return result;
}
```

Build directives (`//>` comments, no Makefile needed):
```
//> include: ./include
//> lib: ./libs
//> link: -lraylib -lm
//> cflags: -Ofast
//> pkg-config: gtk+-3.0

import "raylib.h"

fn main() { ... }
```
```
//> linux: link: -lm
//> windows: link: -lws2_32
//> macos: framework: Cocoa
```
```
//> include: ${HOME}/mylib/include
//> lib: ${ZC_ROOT}/std
```
- Directives: `link`, `lib`, `include`, `framework`, `cflags`, `define`, `pkg-config`, `shell`, `get`.
- OS guards: `linux:`, `windows:`, `macos:` / `darwin:`. `${VAR}` expands env vars.

Keywords reserved in Zen C:
- Declarations: `alias def enum fn impl import let module opaque struct trait union use`.
- Control flow: `break catch continue defer else for goto if loop match return try while`.
- Special: `asm assert comptime const embed launch ref sizeof static test volatile`; constants `true false null`; operators `and or`.
- C keywords (`auto case char default do double extern float inline int long ...`) are reserved too.

---

## 13. Comptime (Compile-Time Execution)
URL: https://zenc-lang-ce.github.io/docs/tour/13-comptime/

```
comptime {
    yield("def build_date = \"2024-01-01\";");
}

println(f"Build Date: {build_date}");
```
- `yield(str)` / `code(str)`: emit generated source. All code generation must use `yield()` or `code()`. Old `printf`/`println` generation no longer works.

Helper functions (inside `comptime`):
| Function | Description |
|---|---|
| `yield(str)` | Emit generated source code |
| `code(str)` | Alias for `yield()` |
| `compile_error(msg)` | Halt compilation with fatal error |
| `compile_warn(msg)` | Emit compile-time warning |

```
comptime {
    compile_warn("Generating optimized code...");

    let ENABLE_FEATURE = 1;
    if (ENABLE_FEATURE == 0) {
        compile_error("Feature must be enabled!");
    }

    code(r"let FEATURE_ENABLED = 1;");
}
```

Variables and control flow:
```
comptime {
    let x = 10;
    let y = 20;
    let sum = x + y;

    if (sum == 30) {
        yield("def SUM_OK = 1;");
    }

    let total = 0;
    for i in 0..5 {
        total = total + i;
    }
    if (total == 10) {
        yield("def LOOP_OK = 1;");
    }
}
```

Runtime assertions at compile time:
```
comptime {
    expect(1 + 1 == 2, "basic math verified");
    expect(2 * 3 == 6, "multiplication verified");
    expect(10 > 5,     "comparison verified");
}
```
- A failing `expect` halts compilation.

Build metadata:
| Constant | Type | Description |
|---|---|---|
| `__COMPTIME_TARGET__` | string | `"linux"`, `"windows"`, or `"macos"` |
| `__COMPTIME_FILE__` | string | current source filename |

```
comptime {
    let target = __COMPTIME_TARGET__;
    yield("def PLATFORM = \"");
    yield(target);
    yield("\";");
}

println(f"Running on: {PLATFORM}");
```

`@comptime` functions (callable from comptime blocks and runtime code):
```
@comptime
fn double_ct(x: int) -> int {
    return x * 2;
}

comptime {
    expect(double_ct(21) == 42, "@comptime function works");
}
```
- Tip: use raw strings in comptime for generated code with braces: `code(r"fn test() { return 42; }")`. In `f"..."`, braces are escaped with `{{` and `}}`.

---

## 14. C Interoperability
URL: https://zenc-lang-ce.github.io/docs/tour/14-interop/

Trusted import (no type checking by Zen C; errors caught later by C compiler):
```
//> link: -lm
import "math.h" as c_math;

fn main() {
    // Compiler trusts correctness; emits 'cos(...)' directly
    let x = c_math::cos(3.14159);
}
```

Explicit FFI (type checked):
```
include <stdio.h> // Emits #include <stdio.h> in generated C

// Define strict signature
extern fn printf(fmt: char*, ...) -> c_int;

fn main() {
    printf("Hello FFI: %d\n", 42); // Type checked by Zen C
}
```

- `import "file.h"`: registers header as a named module (`file::fn()`).
- `include <file.h>`: only emits `#include` into generated C. No symbols added; use `extern fn`.

Standard library modules listed in this page: `std/vec`, `std/string`, `std/map`, `std/fs`, `std/io`, `std/json`, `std/thread`, `std/net`, `std/regex`, `std/simd`, among others (see section 18).

---

## 15. Unit Testing Framework
URL: https://zenc-lang-ce.github.io/docs/tour/15-unit-testing-framework/

```
import "std/io.zc"

test "unittest1" {
    println("This is an unittest");

    let a = 3;
    assert(a > 0, "a should be a positive integer");

    println("unittest1 passed.");
}
```
- `test "name" { ... }` blocks. Tests do not require a `main`.
- `assert(condition, message)`: fails the test with the message if false. Outside a `test` block a failing `assert` stops the program with exit code 1.
- Run all top-level tests in a file: `zc run my_file.zc`. `zc run main.zc a b` passes `a` and `b` to the program (extra source files after the first are only read by `zc build`).

Tooling (not syntax):
- Separate programs: `zc-lsp` (language server over stdio, JSON-RPC 2.0), `zc-repl`, `zc-doc`, `zc-format`. `zc lsp`, `zc repl`, `zc doc` and `zc format` still work but are deprecated; `--zen` is gone.
- `zc-repl`: a line at a time; `zc-repl -c '<line>'` runs one line. Commands: `:help`, `:quit`, `:clear`, `:history`, `:undo`, `:delete <n>`, `:edit [n]`, `:reset`, `:vars`, `:funcs`, `:structs`, `:imports`, `:show <name>`, `:type <expr>`, `:doc <name>`, `:c <code>`, `:time <expr>`, `:watch <expr>`, `:unwatch <n>`, `:run`, `:save <file>`, `:load <file>`, `:reload`, `:plot <array>`, `! <cmd>`. The session is saved to `~/.zenc_history` on exit and loaded again on start (`:reset` empties it). `:run`, `:time`, `:type`, `:c` and `:vars` call `zc`, so keep `zc-repl` next to it.
- Debugging with LLDB/GDB. The page gives VS Code `tasks.json` and `launch.json` examples building with `-g -O0`.

---

## 16. Diagnostics
URL: https://zenc-lang-ce.github.io/docs/tour/16-diagnostics/

Warning categories (enable with `-W<cat>`, disable with `-Wno-<cat>`):
| Category | Covers | Default |
|---|---|---|
| `INTEROP` | C header imports, undefined extern functions | Off |
| `PEDANTIC` | Extra strict checks | Off |
| `UNUSED` | Unused variables, params, functions | On |
| `SAFETY` | Null pointer access, division by zero | On |
| `LOGIC` | Unreachable code, constant comparisons | On |
| `CONVERSION` | Implicit or narrowing conversions | On |
| `STYLE` | Style issues such as shadowing | On |

```
# Compile with C interop warnings enabled
zc app.zc -Winterop

# Compile with all warnings enabled except for unused code
zc app.zc -Wall -Wno-unused
```
- `-Wsafety` activates all safety checks. `-Wextra` is stricter (equivalent to `-Wpedantic`).
- Specific diagnostic IDs also work with `-W` / `-Wno-`.
- `c_function_whitelist` in `zenc.json` silences undefined-function warnings for listed C functions.

Backends and interop:
```
zc run app.zc --cc clang
zc run app.zc --cc zig
zc app.zc --cpp                       # C++ via g++
zc transpile app.zc --cpp
zc run app.zc --cuda
zc transpile app.zc --cuda -o app.cu
zc app.zc --objc --cc clang
```
- Backends: GCC, Clang, Zig (all features) and TCC (`--cc`; about 98%: no Intel asm, no `__attribute__((constructor))`).

C++ interop:
```
include <vector>
include <iostream>

raw {
    std::vector<int> make_vec(int a, int b) {
        return {a, b};
    }
}

fn main() {
    let v = make_vec(1, 2);
    raw { std::cout << "Size: " << v.size() << std::endl; }
}
```

CUDA:
```
launch kernel_name(args) with {
    grid: num_blocks,
    block: threads_per_block,
    shared_mem: 1024,  // Optional
    stream: my_stream   // Optional
};

import "std/cuda.zc"

@global
fn add_kernel(a: float*, b: float*, c: float*, n: int) {
    let i = thread_id();
    if i < n {
        c[i] = a[i] + b[i];
    }
}

fn main() {
    def N = 1024;
    let d_a = cuda_alloc<float>(N);
    let d_b = cuda_alloc<float>(N); 
    let d_c = cuda_alloc<float>(N);
    defer cuda_free(d_a);
    defer cuda_free(d_b);
    defer cuda_free(d_c);

    launch add_kernel(d_a, d_b, d_c, N) with {
        grid: (N + 255) / 256,
        block: 256
    };
    
    cuda_sync();
}

let d_ptr = cuda_alloc<float>(1024);
cuda_copy_to_device(d_ptr, h_ptr, 1024 * sizeof(float));
defer cuda_free(d_ptr);
cuda_sync();
let i = thread_id(); // Global index
let bid = block_id();
let tid = local_id();
```

Objective-C:
```
//> macos: framework: Foundation
//> linux: cflags: -fconstant-string-class=NSConstantString -D_NATIVE_OBJC_EXCEPTIONS
//> linux: link: -lgnustep-base -lobjc

import "std/io.zc"
include <Foundation/Foundation.h>

fn main() {
    raw {
        NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
        NSLog(@"Hello from Objective-C!");
        [pool drain];
    }
    println("Zen C works too!");
}
```

Raw blocks: `raw { ... }` embeds raw C/C++ code.

Undefined-function warning example from the page:
```
warning: Undefined function 'abs'
  --> main.zc:5:13
   |
5  |     let x = abs(-5);
   |             ^ here
   |
   = note: If this is a C function, it might need to be whitelisted in 'zenc.json'
```

---

## 17. MISRA Rules
URL: https://zenc-lang-ce.github.io/docs/tour/17-misra-rules/

Enable with: `zc build app.zc --misra` (violations are compile-time errors).

Zen-specific rules:
- Zen 1.1: no `raw { }` blocks.
- Zen 1.2: no `plugin ... end` blocks.
- Zen 1.3: no `_` wildcard in `match` on enums. Every variant must be handled.
- Zen 1.4: no preprocessor directives. Use `import` and `def`.
- Zen 1.5: no `var`/`const` for declarations. Use `let` and `def`. (`const` stays valid as a type qualifier.)
- Zen 1.8: no identifier shadowing.
- Zen 2.1: no names starting with `__`, `_[A-Z]`, or `_z_`.
- Zen 2.2: tuples of 3+ fields cannot be function return types or parameters. Use a named struct. 2-tuples are exempt.
- Zen 2.3: `string == string` is forbidden. Use `strcmp()`.

Examples from the page:
```
// Bad:
fn main() {
    raw { int x = 10; }
}
// Good:
fn main() {
    let x = 10;
}

// Bad:
plugin my_plugin
// Good:
import "std/some_module.zc"

enum Color { Red; Green; Blue; }

// Bad -- missing Blue:
fn describe(c: Color) {
    match c {
        Color::Red => { println("red"); }
        Color::Green => { println("green"); }
    }
}

// Good:
fn describe(c: Color) {
    match c {
        Color::Red => { println("red"); }
        Color::Green => { println("green"); }
        Color::Blue => { println("blue"); }
    }
}

// Bad:
#define BUFFER_SIZE 256
#include <stdio.h>
// Good:
def BUFFER_SIZE = 256;
import "std/io.zc"

// Bad:
var x = 10;
const MAX = 100;     // top-level `const` is an error in 0.5 even without --misra
// Good:
let x = 10;
def MAX = 100;       // or: let MAX: const int = 100;

let x = 10;
if true {
    // Bad -- shadows outer x:
    let x = 20;
}
// Good:
if true {
    let inner_x = 20;
}

// Bad:
let __my_var = 10;
let _Reserved = 20;
let _z_internal = 30;
// Good:
let my_var = 10;
let reserved = 20;
let internal = 30;

// Bad -- 3-tuple as return type:
fn get_stats() -> (int, int, int) { ... }
fn process(p: (int, string, bool)) { ... }
// Good -- use a struct:
struct Stats { sum: int; avg: int; max: int; }
fn get_stats() -> Stats { ... }
// OK -- 2-tuples are exempt:
fn get_pair() -> (int, int) { ... }

// Bad (when a, b are string):
if a == b { ... }
// Good:
if strcmp(a, b) == 0 { ... }
// OK -- int, bool, pointer comparisons are safe:
if x == y { ... }
```

Error format:
```
error: MISRA Rule Zen 2.2: tuple with 3 or more fields shall be replaced
       with a named struct (use 'struct' instead of positional tuple)
  --> app.zc:5:1
```

---

## 18. Standard Library Overview

Modules (by name, one-line description from the overview):
- BigFloat: arbitrary-precision float (`std/bigfloat`)
- BigInt: arbitrary-precision integer (`std/bigint`)
- Bits: `rotl`, `rotr` (`std/bits`)
- Complex: complex numbers (`std/complex`)
- Crypto: SHA1 (`std/crypto`); `std/crypto/sha256`
- CUDA: GPGPU (`std/cuda`)
- Encoding: Base64 (`std/encoding`); hex: `std/encoding/hex`; base64: `std/base64`
- Env: environment variables (`std/env`)
- FS: file system I/O, directories (`std/fs`)
- IO: stdin/stdout, formatting (`std/io`)
- Iter: iterator traits (`std/iter`)
- JSON: DOM-style parse/serialize (`std/json`)
- Map: generic hash map (`std/map`)
- Math: constants and functions (`std/math`)
- Mem: memory management, allocators, traits (`std/mem`)
- Net: TCP, UDP, HTTP, DNS, URL (`std/net`)
- Option: `Some`/`None` (`std/option`)
- Path: cross-platform paths (`std/path`)
- Process: process execution (`std/process`)
- Result: `Ok`/`Err` (`std/result`)
- Regex (`std/regex`)
- Random: PRNG, each `Random` has its own generator state (`std/random`)
- SIMD: vector types (`std/simd`)
- Queue: FIFO ring buffer (`std/queue`)
- Set: generic hash set (`std/set`)
- Slice: non-owning array views (`std/slice`)
- Sort: sorting (`std/sort`)
- Stack: LIFO (`std/stack`)
- String: growable heap string (`std/string`)
- Thread: threads and sync (`std/thread`, `std/sync`)
- Time (`std/time`)
- UTF-8 (`std/utf8`)
- Vector: growable array (`std/vec`)
- Also listed: `std/core`, `std/arena`, `std/sys/info`, `std/sys/mman`, `std/sys/signal`, `std/sys/stat`, `std/sys/user`.

Detailed API (Vec/Map/Set/String methods, enum comparison helpers, Option/Result methods) is in per-module pages, not in the tour.

0.5 changes: `to_string()` returns `char*` everywhere (`Complex` and `JsonValue` used to return `String`); JSON `len()` and `BigInt`/`BigFloat` `free_mem()` are deprecated, use `length()` and `free()`; `Vec::index` is gone (`v.get(i)`, `v[i]`); `std/io.zc` provides `print`, `println`, `eprint`, `eprintln` (one string) and `readln`.

---

## Quick reference: items the tour does not document
- `pub` / visibility keyword: not documented. Only `opaque` restricts access.
- Namespaces: `::` is used for module-qualified calls (`c_math::cos`) and enum/generic variants (`Option<int>::Some(x)`, `Shape::Circle(r)`).
- Enum variant comparison (`==`) and variant-check methods: not documented. Use `match` (must be exhaustive under `--misra`).
- Option/Result construction: `Some(x)`, `None`, `Ok`, `Err` appear in examples; `Option<int>::Some(...)` form also used. `?` try operator documented in section 6.
- Vec/Map/Set/String APIs: only module names listed (section 18).
- Allocators (std/mem, std/arena): only named, no examples.
- Pattern guards and nested patterns in `match`: not shown.
- `const self`: not documented.
- Move-only semantics for `Option`/`Result`: referenced in section 5 (`ref` binding) and section 8, no further examples.
