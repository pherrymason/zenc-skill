---
name: zenc-lang
description: Verified Zen C (zc) syntax, idioms and compiler gotchas for the current `zc` toolchain, plus an Odin → Zen C mapping. Load before writing, translating or debugging any .zc code, and before briefing a subagent that will write Zen C.
---

# Zen C — what actually works with our `zc`

Everything under "Verified" was compiled and run with builds of `zc` from
[zenc-lang-ce/zenc](https://github.com/zenc-lang-ce/zenc), from `v0.4.4-447`
on; where a behaviour depends on the version, the version is given. The official tour,
condensed, is in `references/tour.md`: it is documentation, not verified
against our compiler — when it disagrees with this file, this file wins.

**Keep this file alive.** When you discover a new working idiom or a new
compiler gotcha, add it here (short, with the minimal code). Compiler bugs
also go in "Compiler bugs found", so they can be reported and fixed.

## Toolchain

```sh
zc run   -w main.zc                 # compile + run (-w silences C warnings)
zc build -w main.zc -o build/main
zc check main.zc                   # front-end only; does NOT catch C-level errors
```

- Since `zc v0.4.4-449` (clean rebuild with the toolchain `PREFIX`) the std is
  found without flags. Passing `-I <toolchain>/share/zenc` is harmless and
  still needed with older binaries. `ZC_ROOT` does not help.
- zsh does not word-split variables: never put `-I path` in one variable.
- `zc check` passes code that later fails in the C compiler (bad casts,
  undeclared constants). Always validate with `zc run`/`zc build`.
- Always pass `-o` to `zc build`/`zc run` when a `foo.c` sits next to
  `foo.zc`: without it the intermediate C is written to `./foo.c` and then
  deleted, so your own `foo.c` is lost (bug 87).
- `zc check` does not know `typedef struct {…} V;` from an imported C header
  ("Unknown struct", bug 88) and a type made with `#define` warns "Unknown
  type (assuming external C struct)"; `zc build` compiles both.
- Filter the noisy clang output:
  `zc run -w f.zc 2>&1 | grep -vE 'warning:|note:|^[0-9]+ warnings' | grep -vE '^\s+[0-9~^|]'`

## Tests

```zc
test "facts about a person are counted" {
    assert(case_file.facts_about(p) == 1, "one fact");   // stops this test
    expect(other == 2, "non-fatal");                       // records, continues
}
```

A file with `test` blocks and no `main` runs them with `zc run`. Output:
`TEST: <name> ... FAIL` / `N test(s) failed`; exit code = failures.

The message of `assert` must be a string literal: `assert(ok, s.c_str())`
is "Unexpected token '.' while parsing expression" (verified with
`v0.5.2-rc2-130`). Print the value before the assert instead.

## Verified idioms

### Names taken by the std
Do not name a type like a std generic (`Box`, `Vec`, `Option`, `Map`, `Set`,
`Result`...): since the bug 20 fix it is a clear "clashes with the generic
struct" error (before, the two were silently mixed).

### Function pointers (`fn*`)
- `alias Op = fn*(Cpu*, Arg) -> bool;` and a method as value: `Cpu::lda`
  (call it with the receiver first: `inst.method(self, arg)`). A zeroed
  struct leaves it `NULL` (`if inst.method == NULL`).
- An array of `fn*` works as a field or a local (bug 141, fixed in PR #395,
  verified with `v0.5.2-rc1-80`): `ops: Op[256];`, `t.ops[1] = Cpu::dec;`,
  `t.ops = [Cpu::inc, Cpu::dec];`, `let a: Op[2] = [f, g];`, a zeroed entry
  is `NULL`, call it with `t.ops[1](&c, 2)`. Also `alias Pair = Op[2];` with
  `Pair*`, `sizeof(Pair)` and capturing it in a lambda. Older binaries
  needed the `fn*` wrapped in a `@derive(Copy)` struct.
- Assigning an array literal to an array field works: `self.xs = [1, 2, 3];`.
  So does `p.xs = arr;` with an array variable. But an array **variable** as
  a field value inside a struct literal (`P{ xs: arr }`) passes `zc check`
  and is invalid C (bug 172): write the literal in place
  (`P{ xs: [a, 0, 0] }`) or assign after building the struct.
- `zc check` misses three errors that clang then reports: a method a trait does
  not declare (`store.Read()` when it has `read`, bug 170), an
  undeclared variable whose name is a parameter of any other function
  (bug 171), and a field the struct does not have (`self.flag6` for
  `flags6`, bug 174; inside `&` it shows up as "Bitwise operator '&'
  requires integers"). And with any std import (every std module includes C
  headers), an undefined function is not reported at all (bug 175): a missing
  import shows up only as clang's "call to undeclared function". Validate with
  `zc run`/`zc build`.

### Built-in types
`byte` (= `uint8_t`) and `rune` are primitives, like `u8`…`u128`, `usize`,
`f32`/`f64` (see `src/ast/primitives.c`): no `alias` needed.

### C keywords
A C keyword (`double`, `int`, `char`, `float`, `long`, `unsigned`, `register`, `short`...) cannot
name a variable, parameter, field or free function: it is a clear error since
the bug 29 fix (before, the generated C broke). Methods may use them
(`fn default()`), since they are emitted as `Type__name`.

### Reserved words
`trait`, `test`, `repeat`, `loop`, `guard` and `unless` are keywords
(verified): they cannot name a variable, parameter, binding or field
(`trait_value`, `test_id`, `asked_again` instead). `and` and `or` are
reserved too, **also as method names** ("Cannot use reserved keyword 'and'
as an identifier", verified with `v0.5.2-rc1-80`): a 6502 `and` is written
`and_`. `C::not` as a method value gives "Expected identifier after ::";
`xor` works. `await` gives "'await' was
removed". Other language keywords from the tour that are likely reserved too:
`defer`, `def`, `alias`, `opaque`, `use`, `or`, `comptime`, `embed`. Names
that look risky but work: `autofree`, `async`, `step` (as variables), `Trait`
(type), `Value`, `Source`, `Subject`, `Line`.

### Removed syntax (since `v0.4.4-670`)
The original removed these on 2026-10-25; each now gives a migration error:
`autofree let p = …` → `defer free(p)` or `Drop`; `async`/`await` →
`std/thread.zc`; `unless c { }` and `guard c else { }` → `if !c { }`;
`repeat n { }` → `for _ in 0..n { }`; `do { } while c;` → `while`.

### Declarations and constants
- `let x = 1;` mutable, inferred. `let x: u8 = 1;`
- Compile-time constants: `def SLOT_COST_EXAMINE = 1;` (top level), also
  typed: `def FNV_OFFSET: u64 = 0xcbf29ce484222325;`.
- Top-level read-only value: `let LABEL: const string = "x";`
- **Not** `const X: u8 = 1;` at top level: since the bug 02 fix it is a
  clear parse error that points to `def` or `let NAME: const Type`.
- Anything else that does not start a declaration at top level (`pub fn`,
  `namespace`, a stray `}`) is an error "Unexpected 'X' at top level"
  (bug 23 fix). Older `zc` skipped it silently. There is no
  `pub` and no `namespace` in Zen C.
- An `extern fn` for a function written in a `raw { }` block must match the
  C prototype exactly: a `char*` parameter is emitted as `char*`, so a C
  `const char*` gives "conflicting types" (verified with `v0.5.2-rc2-130`).
- A global defined in C: `extern let c_counter: int;` (also lists:
  `extern let a: f64, b: Point;`). Typed for the front-end, nothing emitted.
- `comptime` output: string escapes (`\n`, `\"`, `\x41`) are processed, and
  a `comptime` block inside a function emits statements (bugs 25 and 31).
- Zero-init a struct: `let s = State {};`

### Declaration order
- Since `zc v0.4.4-571` the bodies of functions, methods and `test` blocks
  are parsed after every declaration of the program, imports included. A body
  can use functions, methods, `impl`s (also `impl Trait for X`, so implicit
  trait conversions work), generic functions and structs, overloaded
  operators and default arguments declared further down the file.
- Exception: the bodies of generic templates (`fn f<T>`, methods of an `impl`
  on a generic type) are still parsed in place and only see what is above.
- Circular imports are still an error (see Modules).

### Expressions over several lines
Break a long expression after the operator, never before it:
`let w = a / 2.0 +\n    b / 3.0;` works, while a line that starts with
`+ b / 3.0` is "Unexpected token '+' while parsing expression" (verified
2026-11-23, any binary operator, ints and floats).

### Casts
- C-style only: `(int)slot`, `(usize)raw`, `(u64)1 << (u64)e`.
- `x as T` is not a cast: a clear error since the bug 01 fix.

### Structs, methods, `self`
```zc
@derive(Copy)
struct TimeWindow { start_hour: u8; span_hours: u8; }

impl CaseFile {
    fn new() -> CaseFile { return CaseFile { entries: Vec<Fact>::new() }; }  // static: no self
    fn record(self, fact: Fact) { self.entries.push(fact); }                // self is a POINTER
}
```
- `self` is always a pointer: fields via `self.x`, whole value via `*self`.
  Mutating through `self` mutates the caller's value.
- `.x` inside a method is shorthand for `self.x`.
- `@derive` knows only `Clone`, `Copy`, `Debug`, `Eq`, `FromJson`, `ToJson`
  (there are no user-defined derives). Any other name is an error since the
  bug 39 fix (`zc v0.4.4-557`); before, a typo like `@derive(Cpy)` was
  silently ignored. Traits cannot have default method bodies either.
- `.` auto-dereferences pointers: `case_file.entries` works on `CaseFile*`.
- `impl T { ... }` can be split across several files (each importing the
  file that declares `T`). Use it to group behaviour by topic.

### Temporaries
- Calling a method or an overloaded `==` on a temporary works, including a
  field of a call result (`pairs.get(0).id == id`, bug 19 fixed).
- A function cannot return a fixed array (`-> Item[3]`): return a struct
  holding the elements.

### Move semantics — the big difference from Odin/C
- Structs **move** on assignment and when passed by value. Using the source
  afterwards is a compile error: `Use of moved value 'bag'`.
- Plain-data structs (only scalars / other Copy structs / enums without
  resources): mark `@derive(Copy)` (or `@derive(Eq, Copy)`).
- Structs owning a `Vec`/`String`/etc.: never Copy; pass them as `T*`
  (`fn score(case_file: CaseFile*)`, call with `score(&cf)`).
- `for x in vec` over a `Vec` of non-Copy structs works and does not consume
  the Vec. To mutate elements, index: `let fact = vec.get_ref(i);`

### Identifiers / IDs (Odin `distinct u32`)
One generic identifier with a phantom kind gives distinct types without
repeating code:
```zc
@derive(Copy)
struct Identifier<K> { value: u32; }
impl Identifier<K> {
    fn none() -> Identifier<K> { return Identifier<K> { value: 0 }; }
    fn of(raw: u32) -> Identifier<K> { return Identifier<K> { value: raw }; }
    fn is_none(self) -> bool { return self.value == 0; }
    fn eq(self, other: Identifier<K>) -> bool { return self.value == other.value; }  // also gives ==
}
struct PersonKind {}
alias PersonId = Identifier<PersonKind>;
```
- `@derive(Eq, Clone, Debug)` work on generic structs and enums since the bug 11
  fix (`zc v0.4.4-562`); before, no instance got the methods. The derived
  `eq` takes the other value by pointer: `a == b`, `a != b` or `a.eq(&b)`
  (not `a.eq(b)`). Write `eq` by hand to take it by value. `a != b` uses
  `eq` when there is no `neq`, also for a hand-written `eq` on a generic.
- Passing a `PropId` where a `PersonId` is expected is rejected by `zc` (and
  so by the LSP) since the bug 14 fix (`zc v0.4.4-555`), by value, through a
  pointer, in methods and in `Vec`/`Option`: "Expected
  'Identifier<PersonKind>', but got 'Identifier<PropKind>'". Before, only clang
  caught it by value, and through a pointer nothing did.
- Non-generic alternative: `@derive(Eq, Copy) struct PersonId { value: u32; }`.
- `opaque alias PersonId = u32;` works since the bug 03/04, 35 and 36 fixes
  (`zc v0.4.4-553`). Outside the defining file it is a distinct type for
  `let`, `==` and arguments (free functions and methods, also `Vec<PersonId>`
  and `Option<PersonId>`): passing an `ItemId` or a `3` where a `PersonId` is
  expected is "Type validation failed". Inside the defining file it converts
  to and from `u32`, does arithmetic and compares with numbers
  (`*self == 0`, `*self + 1`), but never converts into another alias (an
  `ItemId` is not a `PersonId` there either). Values out of `Option`/`Vec`
  keep the alias type (`found.unwrap().raw()`). But an opaque alias takes no
  generic `impl`: each ID would repeat its methods, so for a family of IDs
  `Identifier<K>` is the better fit.
- An opaque alias of another opaque alias breaks the C output (bug 37).

### Enums
```zc
enum Slot { None = 0, Victim, Cause, Weapon }   // plain: ==, (int)slot, index arrays with it
enum Value {                                     // tagged union with payloads
    Nothing,
    Person(PersonId),
    Window(TimeWindow),
}
```
- Payload-less variants are written **without `()`**, in expressions and in
  patterns: `slot != Slot::None`, `return Value::Nothing;`. Exception: a
  variant of a generic enum instance outside `return` needs the `()`
  (`let n = Maybe<int>::Nothing();`, bug 40). (Before the bug
  09/10 fix, a variant name shared by two enums emitted a function pointer.)
- Calling a method directly on a variant works with or without `()` since
  the bug 26 fix (`SampleKit::Swab.inputs()`).
- Bare variants also let `zc` see the type of comparisons: `self == Slot::Motive`
  inside `impl Slot` is rejected (`self` is `Slot*`); write `*self == ...`.
- `(int)slot` to index `int[N]` arrays (Odin enumerated arrays `[Slot]T` →
  `T[SLOT_COUNT]`, with `def SLOT_COUNT = 8;`).
- A method of a plain enum can return `Vec<ThatEnum>` (bug 22, fixed).
- A plain enum can be a payload (`Motive(Motive)`) since the bug 08 fix.
  Older binaries needed a wrapper struct:
```zc
@derive(Copy)
struct MotiveBox { motive: Motive; }
enum Value { Nothing, Motive(MotiveBox), ... }
impl Value {
    fn motive(motive: Motive) -> Value { return Value::Motive(MotiveBox { motive: motive }); }
}
```
- Structs, identifiers and primitives as payloads are fine. Tagged enums are
  Copy (reuse after passing by value is fine) and can live in `@derive(Copy)`
  structs.
- Struct literals zero-fill omitted fields: `Fact { id: x, value: v }`.

### match
```zc
match slot {
    Slot::Victim || Slot::Author => { return true; },   // OR: `||`, `or` or `,` — NOT `|`
    _ => { return false; },
}
match value {
    Value::Person(p) => { ... },
    Value::Window(ref w) => { ... },   // ref: w is a pointer, value not moved
    _ => {},
}
```
- Prefer `{ ... }` blocks with explicit statements for arms that do things.
- `match` as an expression works (verified with `v0.4.4-678`): bindings have
  the payload type and take the same patterns as a match statement (literals,
  `1 || 2`, ranges `3..10` with the end excluded, strings). An arm's value can
  be another `match`, an `if` expression or a string literal, and an arm can
  leave with `return` or `assert`:
```zc
let same = match v { Value::Hour(b) => a == b, _ => false };
let size = match n { 0 => 0, 1 || 2 => 1, 3..10 => 2, _ => 3 };
let half = match v { Value::Hour(h) => if h > 12 { 2 } else { 1 }, _ => 0 };
let name = match v { Value::Hour(_h) => "hour", _ => "day" };
let hour = match v { Value::Hour(h) => h, _ => return -1 };
```
  (Bugs 06, 80, 83 and 84, fixed in `v0.4.4-677`/`678`.)
- An `if` expression with string literal branches (bug 85): the plain form
  `let x = if c { "a" } else { "b" };` works since `v0.5.2-rc2-130`, but an
  `else if` chain still fails with "a string on its own no longer prints"
  (`if c { "a" } else if d { "b" } else { "c" }`). Use a `match`, or assign
  inside `if` statements.
- An arm without braces cannot use the `println "…"` shorthand (bug 81):
  `"a" => { println "a"; }`.
- To mutate a payload through a pointer, match the pointer: `match self
  { E::A(ref m) => { m.count = 1; } }`, `match p { ... }`. With `match *self`,
  `match *p` or `match *param` the C copies the enum first
  (`E _temp = (*p);`) and `ref m` points into that copy: the write is
  silently lost (issue #308, 2026-11-12). A variable or a field as subject is
  fine, and reading works either way.
- Struct patterns with field values (`Opt{ has: true, val: v }`) do not check
  the value (the arm always matches) and do not compile for a non-generic
  struct (bug 82). Match on an enum instead.
- Methods on a match binding work (`Value::Window(mine) => { return
  mine.eq(x); }`), also when `impl Window` comes later in the file (bug 12, no
  longer reproduces; since `v0.4.4-571` bodies see every declaration). The
  clean pattern for "same variant and same content" is one level of match
  plus `as_*` accessors:
```zc
fn eq(self, other: Value) -> bool {
    match *self {
        Value::Nothing => { return other.is_nothing(); },
        Value::Person(mine) => { let theirs = other.as_person(); return theirs.is_some() && theirs.unwrap() == mine; },
        Value::Window(mine) => { let theirs = other.as_window(); return theirs.is_some() && theirs.unwrap().eq(mine); },
    }
    return false;
}
```
- An exhaustive match that uses `||` patterns still warns "Add a default
  '_' case"; harmless.
- A `match` whose arms all `return` ends the function when it covers every
  variant (plain or with payloads) or has a `_` arm: no final `return` is
  needed, and one there warns "Unreachable code detected" (verified with
  `v0.5.2-rc1-80`). Without every case it is "may not return a value on all
  code paths". (Older binaries needed the final `return`.)
- `panic(...)` and a call to a `@noreturn` function end the flow, as
  `return` does (bug 173, PR #408; in the toolchain since
  `v0.5.2-rc1-96`): `fn f() -> int { panic("todo"); }` and a last arm
  `_ => panic(...)` compile, and code after them is "Unreachable code".
  C's `exit(...)` still does not: wrap it in a `@noreturn fn`.
- `panic(f"opcode 0x{op:02X}")` works: the message can be an f-string with
  format specs.
- There is no `if let`. To ask "is it variant X?" write a method:
```zc
impl Value {
    fn as_person(self) -> Option<PersonId> {
        match *self {
            Value::Person(p) => { return Option<PersonId>::Some(p); },
            _ => { return Option<PersonId>::None(); },
        }
        return Option<PersonId>::None();
    }
}
```
- Equality of tagged enums: write `fn eq(self, other: Value) -> bool` with a
  nested match per variant (defining `eq` also overloads `==`), or use
  `@derive(Eq)`: since the bug 41 fix (`zc v0.4.4-564`) it compares the
  variant and its values with `==` (before, only the variant). The values'
  types need `==`: a struct or enum payload without `eq` is a C error. A
  struct deriving Eq compares a field of such an enum the same way.
- A variant of a generic enum with several values (`Pair(T, int)`) and a
  variant whose only value is a tuple (`Duo((int, int))`) cannot be
  constructed (bug 43).

### Traits
```zc
trait Availability {
    fn is_enabled(self) -> bool;
    fn slot_cost(self) -> u8;
}
impl Availability for ActionAvailability {
    fn is_enabled(self) -> bool { return self.enabled; }
    fn slot_cost(self) -> u8 { return self.cost; }
}
fn enabled_cost(gate: Availability) -> int { ... gate.slot_cost() ... }
enabled_cost(&action_availability);   // a trait value is a reference: pass &x
```
- A trait-typed parameter or variable holds a pointer to the value
  (`let shape: Shape = &circle;`); calls dispatch dynamically. In the C it is
  `{ void* self; VTable* vtable; }`.
- `&x` converts to a trait value both for free functions and for methods:
  `game.charge(&result)` (bug 21, fixed). **Only for `&identifier`**: `&s.field`
  does not convert (`let t: Header = &pak.header;`, `take(&pak.header)` and
  `&self.header` are all rejected by `zc check`), and the explicit cast
  `(Header)&pak.header` is dropped in the C (bug 132). Workaround: a named
  pointer first — `let raw: InesHeaderV1* = &pak.header; let t: Header = raw;`.
- Implement with `impl Trait for Type { ... }` (or
  `impl Availability for ActionAvailability`): every method of the trait, same
  signature. A trait method declared **without** `self` (`fn kind() -> u8;`)
  is static, implements and dispatches fine through a trait value, but cannot
  read the fields — for Go-style interfaces write `fn x(self) -> u8` (`self` is
  a pointer to the concrete type).
- Calling the methods directly on the concrete value (`h.program_size()`)
  works too, with or without an `impl Trait`.
- A `.zc` that builds a trait value must (transitively) import the file with
  the `impl Trait for X`, or C fails with "incompatible type".
- A method named like a field (`enabled` vs `is_enabled()`) is avoided for
  clarity; not verified whether it clashes.
- Several traits may share a method name (`slot_cost` in two traits).

### Default arguments
- Work on free functions: `fn add(amount: int, extra: int = 5)`, also with
  enum defaults: `slot: Slot = Slot::Victim()`.
- Work on methods too (bug 16, fixed): `fn link(self, origin: UnknownId,
  note: string = "")` called as `case_file.link(origin)`.
- A default can be any expression evaluated at the call:
  `weights: ConfidenceWeights = ConfidenceWeights::neutral()`.
- A default must not name another parameter (bug 115, issue #118):
  `fn two(a: int, b: int = a + 1)` is written as is at the call, so `a` is the
  caller's variable (a silently wrong value, or a C error). Pass it explicitly
  or compute it inside the function from an `Option`/sentinel.

### Option, tuples, multiple returns
- `Option<T*>` works: a lookup into a `Vec` of non-Copy structs can return
  a borrowed pointer (`fn person(self, id) -> Option<Person*>` with
  `self.persons.get_ref(i)`). Use it right away; do not store it.
- Odin `(T, bool)` → `Option<T>`: `Option<T>::Some(v)`, `Option<T>::None()`,
  `.is_some()`, `.is_none()`, `.unwrap()`, `.unwrap_or(d)`.
- Tuples: `fn split(n: int) -> (int, bool) { return (a, b); }`,
  `let (half, even) = split(7);`, also holding structs (`-> (Item, int)`,
  bug 17 fixed).

### Collections
- `Vec<T>` (`import "std/vec.zc"`): `new`, `push`, `pop`, `get(i)`,
  `get_ref(i)` (→ `T*`), `set(i, v)`, `length()`, `is_empty()`,
  `contains(v)`, `remove(i)`, `clear()`, `last()`, `clone()`; `for x in v`.
- `std/map.zc` `Map<V>` is **string-keyed only**. For ID-keyed maps use a
  dense table indexed by the identifier (identifiers are small, dense, 0 = none):
```zc
struct IdMap<V> { slots: Vec<Option<V>>; }
impl IdMap<V> {
    fn new() -> IdMap<V> { return IdMap<V> { slots: Vec<Option<V>>::new() }; }
    fn put(self, raw: u32, value: V) {
        while self.slots.length() <= (usize)raw { self.slots.push(Option<V>::None()); }
        self.slots.set((usize)raw, Option<V>::Some(value));
    }
    fn get(self, raw: u32) -> Option<V> {
        if (usize)raw >= self.slots.length() { return Option<V>::None(); }
        return self.slots.get((usize)raw);
    }
}
```
- Odin `bit_set[Enum]` → generic bitset over a plain enum:
```zc
struct EnumSet<E> { bits: u64; }
impl EnumSet<E> {
    fn empty() -> EnumSet<E> { return EnumSet<E> { bits: 0 }; }
    fn add(self, e: E) { self.bits = self.bits | ((u64)1 << (u64)e); }
    fn has(self, e: E) -> bool { return (self.bits & ((u64)1 << (u64)e)) != 0; }
}
```

### Slices (`[T]`, the `[]T` of Go/Odin)
`[T]` is `Slice<T> { data: T*; len: usize }`: a **non-owning** view, copied by
value like a fat pointer. `x[a..b]` (end excluded) makes one without copying:
```zc
let prg: [u8] = rom.data[16..16 + prg_len];   // field pointer of a Vec
let tail = raw[start..start + n];             // named T* + variables
let rest = arr[4..];                          // open end: len = len(arr) - 4
let part: [u8] = pak.prg[1..3];               // slice field
```
- Works on a fixed array, a `T*` variable, a slice field and a `Vec`'s `.data`.
- **Not on a `Vec` directly**: `data[16..24]` emits `void *_arr = data;` and a
  `.cap` field (C invalid), and `data[start..end]` gives "Slice Node has NO Type
  Info!" (bug 118, second half). Write `data.data[16..24]`.
- Equivalent without `..`: `Slice<u8>::new(&rom.data[16], len)` (import
  `std/slice.zc`).
- No bounds checks: `end > len` is silently out of range. The view dies with
  its buffer: don't `push` into the `Vec` after taking one (realloc), and if the
  buffer is a `Vec` that moves into a struct, the heap block does not move, so
  the views stay valid.

### Strings and printing
- `string` = `char*`. A `String` is not a `string`: pass `s.c_str()` where a
  `string` is expected. Literals are fine for static labels. Compare with
  `strcmp(a, b) == 0` (the tour says `string == string` compares values;
  not verified).
- `String` (`std/string.zc`): `String::new("x")`, `append_c("y")`,
  `c_str()`, `length()`, `eq_str("x")`, `starts_with`, `contains_str`.
- Since 0.5 (RFC 0001): `print`/`println`/`eprint`/`eprintln` are functions
  of `std/io.zc` (import it) taking one string, and only `f"..."`
  interpolates: `println(f"a {x} b {obj.field} {fn_call()}");`. A plain
  `"..."` (or `"""..."""`) with `{expr}` is an error; `{{`/`}}` escape only
  inside `f"..."`. `println "x"`, a bare `"x";` and `? "prompt"` are gone
  (input: `readln()`, caller frees, `NULL` at end of input).
- Method calls inside `{}` work, including on a variable that came from a
  method of an enum (bug 05, fixed): `f"{found.unwrap()}"`.
- An `f"..."` used as a value writes into a `static char[8192]` of its own
  call site (verified with `v0.5.2-rc2-130`): the result is overwritten the
  next time that line runs. Two labels built by the same `f"..."` in a loop
  end up equal. Copy what must outlive the next call (`strdup`, an arena).

- A plain `"..."`/`"""..."""` containing `{` (GLSL, JSON) is the "only
  f\"...\" strings interpolate" error: use a raw string, `r"""..."""`
  (verified 2026-11-24 with a GLSL shader as `let X: const string = r"""…""";`).

### Modules
- `import "./relative/file.zc"` (relative to the importing file);
  `import "std/vec.zc"`.
- Imports are transitive and diamond imports are fine.
- **Circular imports are an error** (deliberate: imports are parsed in place,
  depth first). Order files acyclically: put all the types of a package in one
  file (`<package>_types.zc`), then behaviour files that import it.
- Put each `impl` right below its type when its methods only use that type and
  what the types file already imports; move to a topic file only what needs
  other behaviour files. "It compiles" does not prove a method can live there:
  the C is generated from the whole program and resolves calls the parser never
  saw — judge by which functions and constants the methods use.
- **There are no namespaces for free functions**: two modules defining
  `fn describe()` collide in C (`redefinition of 'describe'`), and even
  `import "x.zc" as ns` mangles by file basename (`helpers__describe`), so
  two `helpers.zc` still collide. Rules:
  - Prefer methods (`Type::name` mangles to `Type__name`): type names must be
    globally unique, method names need not.
  - Free functions must have globally unique names.
  - File basenames must be globally unique across the project.

## Odin → Zen C quick map

| Odin | Zen C |
|---|---|
| `X :: distinct u32` | `alias X = Identifier<XKind>;` (see Identifiers) |
| `X :: enum u8 {...}` | `enum X { A = 0, B, ... }` |
| `X :: union {A, B}` | `enum X { Nothing, A(A), B(B) }` (+ `as_a()` / `eq` methods; plain enums boxed) |
| `v.(T)` / `t, ok := v.(T)` | `v.as_t()` → `Option<T>` |
| `bit_set[E]` | `EnumSet<E>` |
| `[E]T` enumerated array | `T[E_COUNT]` indexed by `(int)e` |
| `[dynamic]T` | `Vec<T>` |
| `map[Id]T` | `IdMap<T>` (string keys: `Map<T>`) |
| `[]T` slice param | `Vec<T>*` (or `T*` + count) |
| `proc(s: ^S, ...)` | method `fn name(self, ...)` in `impl S` |
| `(T, bool)` return | `Option<T>` |
| `X :: 3` constant | `def X = 3;` |
| `T(x)` cast | `(T)x` |
| `switch v in u { case A: }` | `match u { U::A(v) => { ... }, _ => {} }` |
| `case .A, .B:` | `E::A || E::B => { ... }` |
| `context.allocator`, `allocator := ...` params | drop them; `Vec`/`String` use malloc |
| `defer` | `defer` |
| `for x, i in arr` | `for i, x in arr` (index first) / `for i in 0..v.length()` |

## Compiler bugs found

The bug numbers above are those of a private list kept while writing this
skill; the issue and PR numbers (`#308`, `PR #395`) are those of
[zenc-lang-ce/zenc](https://github.com/zenc-lang-ce/zenc). When you find a new
one: report it there with a minimal repro, and add the workaround here. When
one gets fixed, remove its workaround from this file.
